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
sleep 30 # connection will fail if you curl before MySQL is done setting up
curl http://localhost:8080
```

<img width="656" height="141" alt="image" src="https://github.com/user-attachments/assets/d62ab6ef-bc3b-41bb-b592-365991c1a2c6" />

#### Tear down the stack

```
docker compose down -v
```