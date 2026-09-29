# Docker Compose LAMP Stack Setup

#### Create the project directory

```
mkdir ~/lamp-stack
cd ~/lamp-stack
```

#### Create the db directory

```
mkdir db
```

#### Create the php directory

```
mkdir php
```

#### Create the php/src directory

```
mkdir php/src
```

#### Create docker-compose.yml

```
vi docker-compose.yml
```

```
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppassword
    volumes:
      - db_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - lamp-network

  web:
    build:
      context: ./php
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    volumes:
      - ./php/src:/var/www/html
    depends_on:
      - db
    environment:
      DB_HOST: db
      DB_USER: appuser
      DB_PASSWORD: apppassword
      DB_NAME: myapp
    networks:
      - lamp-network

volumes:
  db_data:

networks:
  lamp-network:
```

#### Create db/init.sql

```
vi db/init.sql
```

```
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO users (name) VALUES ('Alice'), ('Bob');
```

#### Create php/Dockerfile

```
vi php/Dockerfile
```

```
FROM php:8.2-apache

## Install PHP extensions for MySQL connectivity
RUN docker-php-ext-install pdo_mysql mysqli

## Copy application code into the web root
COPY src/ /var/www/html/

# Set correct ownership for Apache
RUN chown -R www-data:www-data /var/www/html
```

## Create php/src/index.php

```
vi php/src/index.php
```

```
<?php
$host = getenv('DB_HOST');
$user = getenv('DB_USER');
$pass = getenv('DB_PASSWORD');
$db   = getenv('DB_NAME');

try {
    $pdo = new PDO("mysql:host=$host;dbname=$db", $user, $pass);
    echo "Connected to MySQL successfully!<br>";
    $stmt = $pdo->query("SELECT NOW() as db_time");
    $row = $stmt->fetch();
    echo "Current DB time: " . $row['db_time'];
} catch (PDOException $e) {
    die("Connection failed: " . $e->getMessage());
}
?>
```
#### Structure
```
lamp-stack/
├── docker-compose.yml
├── db/
│   └── init.sql
└── php/
    ├── Dockerfile
    └── src/
        └── index.php
```

## Build and start the stack

```
docker compose up -d
docker compose ps
```

#### Test with curl

```
# connection will fail if you curl before MySQL is done setting up
curl http://localhost:8080
```

<img width="656" height="141" alt="image" src="https://github.com/user-attachments/assets/d62ab6ef-bc3b-41bb-b592-365991c1a2c6" />

#### Tear down the stack

```
docker compose down
```

# Terraform Lamp Stack

## Create the Terraform project directory

A copy of the Compose project is used as the starting point. The docker-compose.yml file is removed because Terraform replaces it. The db and php directories stay because main.tf references them.

```
cd ~/terraform-infra
cp -r ~/lamp-stack
cd lamp-stack
rm docker-compose.yml
```

## Create main.tf

```
vi main.tf
```

```
# main.tf - LAMP Stack with Terraform (scalable)

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

# --- Singular resources (one per stack) ---

resource "docker_network" "lamp_network" {
  name   = "${var.student_name}-lamp-network"
  driver = "bridge"
}

resource "docker_volume" "db_data" {
  name = "${var.student_name}-db-data"
}

resource "docker_image" "mysql" {
  name = "mysql:8.0"
}

resource "docker_image" "web" {
  name = "${var.student_name}-lamp-web:latest"
  build {
    context    = abspath("${path.module}/php")
    dockerfile = "Dockerfile"
  }
}

resource "docker_container" "db" {
  name  = "${var.student_name}-db"
  image = docker_image.mysql.image_id

  env = [
    "MYSQL_ROOT_PASSWORD=${var.mysql_root_password}",
    "MYSQL_DATABASE=${var.mysql_database}",
    "MYSQL_USER=${var.mysql_user}",
    "MYSQL_PASSWORD=${var.mysql_password}",
  ]

  volumes {
    volume_name    = docker_volume.db_data.name
    container_path = "/var/lib/mysql"
  }

  volumes {
    host_path      = abspath("${path.module}/db/init.sql")
    container_path = "/docker-entrypoint-initdb.d/init.sql"
  }

  networks_advanced {
    name = docker_network.lamp_network.name
  }
}

# --- Scalable resource (multiple instances) ---

resource "docker_container" "web" {
  count = var.web_count
  name  = "${var.student_name}-web-${count.index}"
  image = docker_image.web.image_id

  ports {
    internal = 80
    external = var.web_port + count.index
  }

  volumes {
    host_path      = abspath("${path.module}/php/src")
    container_path = "/var/www/html"
  }

  env = [
    "DB_HOST=${var.student_name}-db",
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]

  networks_advanced {
    name = docker_network.lamp_network.name
  }

  depends_on = [docker_container.db]
}
```
| Docker Compose | Terraform Resource | Notes |
|---|---|---|
| `services.*.image` | `docker_image.*` | Pulls or builds the image |
| `services.*` (container) | `docker_container.*` | Runs the container |
| `services.*.environment` | `docker_container.*.env` | Map of environment variables |
| `services.*.ports` | `docker_container.*.ports` | Internal vs external ports |
| `services.*.volumes` | `docker_container.*.volumes` | Mounts volumes or bind mounts |
| `services.*.depends_on` | `depends_on` in HCL | Startup ordering |
| `volumes.*` | `docker_volume.*` | Named volumes for persistence |
| `networks.*` | `docker_network.*` | Bridge or overlay networks |
| `services.*.build` | `docker_image.*` with `build` | Build from Dockerfile |

## Create variables.tf

```
vi variables.tf
```

```
# variables.tf - All variable definitions for the LAMP stack

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "web_port" {
  description = "Host port for the first web container"
  type        = number
  default     = 8080
}

variable "mysql_root_password" {
  description = "MySQL root password"
  type        = string
  default     = "rootpassword"
  sensitive   = true
}

variable "mysql_database" {
  description = "MySQL database name"
  type        = string
  default     = "myapp"
}

variable "mysql_user" {
  description = "MySQL application user"
  type        = string
  default     = "appuser"
}

variable "mysql_password" {
  description = "MySQL application password"
  type        = string
  default     = "apppassword"
  sensitive   = true
}

variable "web_count" {
  description = "Number of web containers to deploy"
  type        = number
  default     = 1
}
```

## Create outputs.tf

```
vi outputs.tf
```

```
# outputs.tf

output "web_urls" {
  description = "URLs for all web containers"
  value = [
    for i in range(var.web_count) :
    "http://localhost:${var.web_port + i}"
  ]
}

output "container_names" {
  description = "Names of all web containers"
  value       = docker_container.web[*].name
}
```

## Create terraform.tfvars

```
vi terraform.tfvars
```

```
# terraform.tfvars - carterh
student_name = "carterh"
web_port     = 9999
web_count    = 1
```

## Initialize

```
terraform init
terraform validate
```

## Deploy with 1 web container

```
terraform plan
terraform apply
```

<img width="1066" height="362" alt="image" src="https://github.com/user-attachments/assets/e969c05c-385a-4d94-857a-4119544c1fa5" />

```
docker ps --filter "name=carterh"
sleep 30
curl http://localhost:9999
```

```
Connected to MySQL successfully!<br>Current DB time: YYYY-MM-DD HH:MM:SS
```

## Scale to 10 web containers

Change web_count to 10 in terraform.tfvars. Terraform creates 9 more web containers and leaves the other one
```
vi terraform.tfvars
terraform apply
```
<img width="354" height="258" alt="image" src="https://github.com/user-attachments/assets/211c8cec-b805-46b4-b697-78f373a0ff82" />

```
docker ps --filter "name=carterh"
```
<img width="1181" height="267" alt="image" src="https://github.com/user-attachments/assets/069d62ce-7125-4be9-9967-0e4d5a8133d6" />

```
for port in $(seq 9999 10008); do curl -s http://localhost:$port | head -1; echo; done
```
<img width="1113" height="187" alt="image" src="https://github.com/user-attachments/assets/b5a037fa-aa2f-4053-8b6a-02698a169d65" />

#### Scale back to 1 web container

Change web_count back to 1 in terraform.tfvars. Terraform destroys the 9 extra containers.

<img width="394" height="270" alt="image" src="https://github.com/user-attachments/assets/6203416b-079a-41d6-acee-b94ee1557930" />


### Destroy the stack

Removes every container, the network, the volume, and the images. The docker ps check should return no containers

```
terraform destroy
docker ps --filter "name=carterh"
```
