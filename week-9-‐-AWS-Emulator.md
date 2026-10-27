## Local AWS with floci (Module 8 Enrichment)

[Code Here](https://github.com/carterHawke-arch/SYS-350/tree/master/local-aws-floci)

floci is a local AWS emulator that runs in a Docker container and speaks the real AWS API so that developers can test changes to apply to enterprise cloud environments. In this lab I built S3, DynamoDB, Lambda, IAM, EC2, and RDS resources in **one cumulative `main.tf`** that are all run locally.

```
local-aws/
├── docker-compose.yml
├── main.tf
├── .gitignore
├── site/
│   ├── index.html
│   └── error.html
├── lambda/
│   └── lambda_function.py
└── lambda.zip
```

| Service | What It Is on AWS | Section |
|---|---|---|
| S3 | Object storage and static website hosting | S3 Static Website |
| DynamoDB | Managed NoSQL key-value database | DynamoDB + Lambda |
| Lambda | Serverless functions | DynamoDB + Lambda |
| IAM | Roles and policies controlling API access | DynamoDB + Lambda |
| EC2 | Virtual machines (floci runs them as containers) | EC2 Instances, PHP + Apache |
| RDS | Managed PostgreSQL/MySQL (floci runs real DB containers) | RDS Database |

## Installing floci

`docker-compose.yml`
```yaml
services:
  floci:
    image: floci/floci:latest
    ports:
      - "4566:4566"
      - "7001:7001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLOCI_SERVICES_UI_ENABLED=false
```

| Setting | Purpose |
|---|---|
| `4566:4566` | The AWS API endpoint every service uses |
| `7001:7001` | Proxy port for the RDS database, so `psql` can reach it from the host |
| `/var/run/docker.sock` | floci start real containers for Lambda, EC2, and RDS |
| `FLOCI_SERVICES_UI_ENABLED=false` | Skips the web console which would pull a second image |

```bash
docker compose up -d
curl -s http://localhost:4566/_floci/health | python3 -m json.tool
```
<img width="804" height="326" alt="image" src="https://github.com/user-attachments/assets/7d9d51bb-7d98-462e-852e-988e04b3d6eb" />

## Terraform Provider Configuration

`main.tf`
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"

  endpoints {
    s3       = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda   = "http://localhost:4566"
    iam      = "http://localhost:4566"
    ec2      = "http://localhost:4566"
    rds      = "http://localhost:4566"
  }

  access_key = "test"
  secret_key = "test"

  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  s3_use_path_style = true
}
```

| Setting | Purpose |
|---|---|
| `required_providers` | Pins `hashicorp/aws` to `~> 5.0`, the same provider used for real AWS |
| `endpoints` | Sends all six services to floci on `localhost:4566` instead of AWS |
| `access_key` / `secret_key` | credentials, wont run without them |
| `skip_*` flags | Stop the provider from calling real AWS to validate credentials, metadata, and account ID |
| `s3_use_path_style` | Uses `localhost:4566/bucket` URLs instead of `bucket.s3.amazonaws.com` to stay local |

```bash
terraform init
```
<img width="734" height="326" alt="image" src="https://github.com/user-attachments/assets/a9d62e1f-f532-4df1-bcaf-7ccf5dbe1551" />


## S3 Static Website

The site files live on disk in `site/`, and Terraform uploads them.

`site/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>SYS-350 Course Site</title></head>
<body>
  <h1>Hello from S3!</h1>
  <p>This file lives on disk and is uploaded by Terraform.</p>
</body>
</html>
```

`site/error.html` is the same but with a "404 - Page Not Found" heading.

`main.tf`
```hcl
resource "aws_s3_bucket" "website" {
  bucket = "my-course-website"
}

resource "aws_s3_bucket_versioning" "website" {
  bucket = aws_s3_bucket.website.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_website_configuration" "website" {
  bucket = aws_s3_bucket.website.id
  index_document {
    suffix = "index.html"
  }
  error_document {
    key = "error.html"
  }
}

resource "aws_s3_object" "index" {
  bucket       = aws_s3_bucket.website.id
  key          = "index.html"
  source       = "${path.module}/site/index.html"
  source_hash  = filemd5("${path.module}/site/index.html")
  content_type = "text/html"
}

resource "aws_s3_object" "error" {
  bucket       = aws_s3_bucket.website.id
  key          = "error.html"
  source       = "${path.module}/site/error.html"
  source_hash  = filemd5("${path.module}/site/error.html")
  content_type = "text/html"
}
```

| Block | Type | Purpose |
|---|---|---|
| `aws_s3_bucket.website` | Resource | Creates the `my-course-website` bucket |
| `aws_s3_bucket_versioning.website` | Resource | Turns on object versioning |
| `aws_s3_bucket_website_configuration.website` | Resource | Static hosting with `index.html` as the index and `error.html` as the error document |
| `aws_s3_object.index` / `.error` | Resource | Uploads each file from `site/`. `source_hash` (MD5) makes Terraform re-upload when a file changes, and `content_type` is set because S3 doesn't infer it |

```bash
terraform apply -auto-approve
terraform state list | grep aws_s3_object
curl http://localhost:4566/my-course-website/index.html
curl http://localhost:4566/my-course-website/error.html
```
<img width="656" height="403" alt="image" src="https://github.com/user-attachments/assets/6f335f01-9fc9-46dc-9178-087aa06e0d26" />

On floci, a missing key returns a `NoSuchKey` XML error instead of serving `error.html`.

## DynamoDB, Lambda, and IAM

`lambda/lambda_function.py`
```python
def lambda_handler(event, context):
    return {"statusCode": 200, "body": "ok"}
```

```bash
(cd lambda && zip ../lambda.zip lambda_function.py)
unzip -l lambda.zip    # lambda_function.py must be at the zip root
```

`main.tf`
```hcl
resource "aws_dynamodb_table" "items" {
  name         = "CourseItems"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "lambda" {
  name = "lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "api" {
  function_name = "items-api"
  role          = aws_iam_role.lambda.arn
  runtime       = "python3.12"
  handler       = "lambda_function.lambda_handler"
  filename      = "${path.module}/lambda.zip"
}
```

| Block | Type | Purpose |
|---|---|---|
| `aws_dynamodb_table.items` | Resource | `CourseItems` table, on-demand billing, string partition key `id` |
| `aws_iam_role.lambda` | Resource | Execution role with a trust policy letting `lambda.amazonaws.com` assume it |
| `aws_lambda_function.api` | Resource | `items-api` on Python 3.12. The handler `lambda_function.lambda_handler` means file `lambda_function.py`, function `lambda_handler` is not hardcoded |

On real AWS, role would also have  `AWSLambdaBasicExecutionRole` for writing logs

```bash
terraform apply -auto-approve
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
aws dynamodb list-tables --endpoint-url http://localhost:4566
```
<img width="812" height="118" alt="image" src="https://github.com/user-attachments/assets/572f6b0b-25d0-4f65-8da5-f2aacecbcd4f" />

## EC2 Instances

Amazon EC2 is a service that lets you rent virtual computers in the cloud to run your own programs and applications.

```bash
ssh-keygen -t ed25519 -f lab-key -N ""
```

`main.tf`
```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023*-kernel-*-x86_64"]
  }
}

resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow HTTP"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_key_pair" "lab" {
  key_name   = "lab-key"
  public_key = file("${path.module}/lab-key.pub")
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]
  key_name               = aws_key_pair.lab.key_name

  tags = {
    Name = "test-web"
  }
}
```

| Block | Type | Purpose |
|---|---|---|
| `data.aws_ami.amazon_linux` | Data source | Looks up the newest Amazon Linux 2023 AMI. It reads an existing image and creates nothing |
| `aws_security_group.web` | Resource | Allows inbound TCP 80 from anywhere and all outbound traffic |
| `aws_key_pair.lab` | Resource | Registers the public half of `lab-key`. The private key stays local and out of Git |
| `aws_instance.web` | Resource | `t3.micro` instance using the AMI, the security group, and the key pair |

```bash
terraform apply -auto-approve
terraform state show aws_instance.web | grep -E "instance_state|public_ip|private_ip"
docker ps | grep ec2-i-
docker port <web-container-name>      # 22/tcp -> 0.0.0.0:2200
ssh -i lab-key -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=/dev/null -p 2200 root@localhost
cat /etc/hostname
cat /etc/os-release | head -2
```
<img width="500" height="140" alt="image" src="https://github.com/user-attachments/assets/4020b896-2a7b-4aec-8a01-eb97cf855ada" />

<img width="1218" height="408" alt="image" src="https://github.com/user-attachments/assets/27105ad2-ccb2-4c5c-8de9-48fc7f229f13" />

Differences from real EC2:
- The login user is `root`, not `ec2-user`.
- SSH goes through a port Docker makes on the host. 

## RDS Database

floci runs RDS as a real `postgres:16-alpine` container. The `rds` endpoint is added to providers

`main.tf`
```hcl
resource "aws_db_instance" "postgres" {
  identifier     = "student-postgres"
  engine         = "postgres"
  engine_version = "16.3"
  instance_class = "db.t3.micro"

  allocated_storage = 20
  db_name           = "appdb"
  username          = "admin"
  password          = "StudentPass123!"

  skip_final_snapshot = true
}

output "db_endpoint" {
  value = aws_db_instance.postgres.endpoint
}
```

| Block | Type | Purpose |
|---|---|---|
| `aws_db_instance.postgres` | Resource | PostgreSQL 16 database `appdb` with admin credentials. `skip_final_snapshot` lets `destroy` delete it without a snapshot |
| `output "db_endpoint"` | Output | Prints the host and port to connect to |

```bash
terraform apply
aws rds describe-db-instances --endpoint-url http://localhost:4566 \
  --query "DBInstances[].[DBInstanceIdentifier,DBInstanceStatus,Endpoint.Port]" --output table
terraform output db_endpoint
docker run --rm -it --network host postgres:16-alpine \
  psql "host=127.0.0.1 port=7001 user=admin dbname=appdb password=StudentPass123!"
```

```sql
CREATE TABLE students (
  id SERIAL PRIMARY KEY,
  name VARCHAR(50),
  enrolled DATE DEFAULT CURRENT_DATE
);
INSERT INTO students (name) VALUES ('Alice'), ('Bob');
SELECT * FROM students;
```
<img width="459" height="155" alt="image" src="https://github.com/user-attachments/assets/860e2b4e-3764-4f46-9b12-0ccf0c8bfd9e" />

<img width="513" height="43" alt="image" src="https://github.com/user-attachments/assets/0b80615e-8032-4cff-8153-6b7d6fb8cd49" />

<img width="576" height="341" alt="image" src="https://github.com/user-attachments/assets/1bedc3a3-281c-45f3-bda0-352f13be919d" />


## PHP + Apache on EC2 with user_data

`main.tf`
```hcl
resource "aws_instance" "php" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]

  user_data = <<-EOF
              #!/bin/bash
              dnf install -y httpd php php-mysqlnd
              cat > /var/www/html/index.php <<'PHP'
              <?php
              echo "<h1>Hello from PHP " . phpversion() . " on Apache</h1>";
              ?>
              PHP
              mkdir -p /run/php-fpm
              /usr/sbin/php-fpm --nodaemonize &
              sleep 1
              sed -i 's/^Listen 80$/Listen 8080/' /etc/httpd/conf/httpd.conf
              /usr/sbin/httpd
              echo "PHP-APP-READY" > /tmp/php-ready
              EOF

  tags = {
    Name = "php-web"
  }
}
```

| Line | Purpose |
|---|---|
| `dnf install -y httpd php php-mysqlnd` | Installs Apache and PHP, the same as on a real Amazon Linux instance |
| `cat > /var/www/html/index.php` | Writes a page that prints the PHP version |
| `mkdir -p /run/php-fpm` + `php-fpm &` | Creates PHP-FPM's runtime directory and starts it |
| `sed ... Listen 8080` | Moves Apache off port 80 |
| `/usr/sbin/httpd` | Starts Apache by absolute path. The container has no `systemctl` |
| `echo PHP-APP-READY > /tmp/php-ready` | file confirming the script finished |

```bash
terraform apply
# wait ~45 seconds for user_data
docker ps | grep ec2-i-
docker exec <php-container> cat /tmp/php-ready
docker exec <php-container> curl -s http://localhost:8080/
```
<img width="846" height="219" alt="image" src="https://github.com/user-attachments/assets/c1acc04a-1bff-4abf-b466-a5303a1416ec" />

At this point there are two EC2 containers, one for each instance:

| Instance | Container | SSH Port |
|---|---|---|
| `aws_instance.web` | `floci-aws-ec2-i-80b40294457b1efd1` | 2200 |
| `aws_instance.php` | `floci-aws-ec2-i-6544e27737f210bf6` | 2201 |


## Cleanup

```bash
terraform destroy
terraform state list                       # empty
docker ps -a | grep ec2-i-                 # no EC2 containers
aws rds describe-db-instances --endpoint-url http://localhost:4566   # no instances
docker ps                                  # only floci left
```
<img width="859" height="248" alt="image" src="https://github.com/user-attachments/assets/25893047-90b9-4783-88fe-9b04db4df5f9" />

<img width="916" height="326" alt="image" src="https://github.com/user-attachments/assets/9b123d7b-ab6c-422a-bb8c-bf75fe3cfd85" />

## Some things I ran into

- **`public_ip` wasn't `127.0.0.1`.** The lab shows `127.0.0.1`, but my floci version showed the private IP (`172.31.32.10`) in both fields. floci makes up this value because it is a container. It doesn't affect SSH, which goes through the port on localhost.
- **`db_endpoint` was `172.18.0.2:7001`, not `localhost:7001`.** this is floci's address on the Docker network. Port 7001 is also mapped to the host, so `127.0.0.1:7001` reaches the same database.
- **Two EC2 containers in Lesson 8.** One belongs to `web` and one to `php`

