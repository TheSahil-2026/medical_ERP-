# Medical ERP Deployment on Docker

## Project Name

**Medical ERP Web Application Deployment using Docker, Docker Compose, MongoDB and AWS EC2**

---

# Project Overview

In this project, we are deploying a **Medical ERP Web Application** using Docker.

The application contains different services:

- User Service
- Product Service
- Order Service
- Frontend
- MongoDB Database

We are using **Docker Compose** to build and run all services together.

---

# Project Flow

```text
                    User
                      |
                      |
                  Browser
                      |
                      |
                EC2 Public IP
                      |
                    Nginx
                      |
        --------------------------------
        |              |               |
   User Service   Product Service   Order Service
        |              |               |
        --------------------------------
                      |
                  MongoDB
        -----------------------------
        |             |             |
     user_db      product_db      order_db
```

---

# Services / Tools Used

| Service / Tool | Use |
|---|---|
| AWS EC2 | Server for deploying the application |
| MongoDB | Database |
| Docker | Containerize application services |
| Docker Compose | Run and manage all containers together |
| Nginx | Connect frontend and backend services |
| GitHub | Store and clone application code |

---

# Step 1: MongoDB Setup

1st of all set the MongoDB.

## Create Cluster

1. Click on **Create Cluster**.
2. Choose **Free**.
3. Enter **Cluster Name**.
4. Select **AWS**.
5. Select **Region**.
6. Click on **Create Deployment**.

---

## Create Databases

Go to **Browse Collections**.

Create 3 DB:

```text
user_db
product_db
order_db
```

These databases are used by their respective services.

```text
User Service     -> user_db
Product Service  -> product_db
Order Service    -> order_db
```

---

## Create Database User

Go to **Database & Network Access**.

Delete existing user and create new user.

```text
Username = admin
Password = <your-password>
```

> **Important:** Do not store the real database password directly in GitHub documentation. Keep it inside the `.env` file or another secure secret location.

---

## Configure IP Access

Go to **IP Access** and add:

```text
0.0.0.0/0
```

> **Important:** `0.0.0.0/0` allows connection from any IP address. This is useful for this learning project, but for production we should allow only required IP addresses.

---

## Get MongoDB Connection URL

Go to:

```text
Cluster
   |
   --> Connect
          |
          --> Drivers
```

Select:

```text
Driver  = Java
Version = 4.3+
```

Copy the connection URL.

Format:

```text
mongodb+srv://<db_username>:<db_password>@<cluster-address>/?appName=<cluster-name>
```

Click **Done**.

Your DB setup is done.

---

# Step 2: Create EC2 Instance

Create an EC2 instance.

Configuration:

```text
Instance Type = c7i-flex.large
Volume        = 20 GB
```

Connect to the EC2 instance.

---

# Step 3: Install Docker

1st update and upgrade the server.

```bash
sudo apt update && sudo apt upgrade -y
```

## Install Docker

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

---

## Add Ubuntu User to Docker Group

No `sudo` will be needed for Docker commands after adding the user to Docker group.

```bash
sudo usermod -aG docker ubuntu
```

---

## Install Docker Compose Plugin

```bash
sudo apt install -y docker-compose-plugin
```

---

## Apply Group Change Without Re-login

```bash
newgrp docker
```

---

## Verify Docker

```bash
docker --version
docker compose version
```

If both commands return their versions, Docker and Docker Compose are installed successfully.

---

# Step 4: Clone GitHub Repository

Clone the Medical ERP repository.

```bash
git clone https://github.com/Rohit-1920/medical_erp.git
```

Go inside the repository.

```bash
cd medical_erp
```

---

# Step 5: Copy Dockerfiles

Copy Dockerfiles into each service folder.

```bash
cp docker/user-service.Dockerfile user-service/Dockerfile

cp docker/product-service.Dockerfile product-service/Dockerfile

cp docker/order-service.Dockerfile order-service/Dockerfile

cp docker/frontend.Dockerfile frontend/Dockerfile
```

Now every service has its required Dockerfile.

---

# Step 6: Copy Nginx Configuration

Copy `nginx.conf` into frontend folder.

```bash
cp docker/nginx.conf frontend/nginx.conf
```

---

# Step 7: Copy .dockerignore Files

Copy `.dockerignore` files for all services.

```bash
cp docker/java.dockerignore user-service/.dockerignore

cp docker/java.dockerignore product-service/.dockerignore

cp docker/java.dockerignore order-service/.dockerignore

cp docker/frontend.dockerignore frontend/.dockerignore
```

---

# Step 8: Copy docker-compose.yml

Copy `docker-compose.yml` to repo root.

```bash
cp docker/docker-compose.yml .
```

The `docker-compose.yml` file is used to manage all application containers together.

---

# Step 9: Create .env File

Create `.env` file.

```bash
nano .env
```

Paste the required details correctly.

```text
MongoDB Connection URLs
JWT Secret
IP Address
```

Make sure:

- Paste connection URL on correct DB.
- Paste JWT secret correctly.
- Paste IP address correctly.

Save the file.

---

# Step 10: Build and Start Everything

Build and start all containers.

```bash
docker compose up --build -d
```

Here:

```text
up       = Create and start containers
--build  = Build images before starting containers
-d       = Run containers in background
```

---

# Step 11: Check Containers

Check all containers are running.

```bash
docker compose ps
```

Make sure all required containers are in running state.

---

# Step 12: Verify Health Endpoints

Verify health endpoints through Nginx.

## User Service

```bash
curl http://localhost/api/user/actuator/health
```

## Product Service

```bash
curl http://localhost/api/product/actuator/health
```

## Order Service

```bash
curl http://localhost/api/order/actuator/health
```

All must return:

```json
{"status":"UP"}
```

If all services return `"UP"`, services are running properly.

---

# Step 13: Bootstrap Organizations and Users

Run:

```bash
bash docker-seed.sh
```

This will bootstrap the required organizations and users.

---

# Step 14: Access Medical ERP Application

Finally all setup is done.

Copy the **EC2 Instance Public IP Address** and paste it into the browser.

```text
http://<EC2-PUBLIC-IP>
```

You will see the **Medical ERP Application**.

---

# Application Testing

Deployment is not complete until we test the application.

## Test 1: Login as Distributor

1. Open Medical ERP application.
2. Login as a **Distributor**.
3. Add products.
4. Check that products are added successfully.

---

## Test 2: Login as Hospital

Now logout from Distributor.

Again login as **Hospital**.

1. Check available products.
2. Order some products.
3. Check if order is successful.

---

## Test 3: Order Approval

For order approval, run:

```bash
bash docker-add-stock.sh
```

Now check the order again.

---

# Final Testing Flow

```text
Login as Distributor
        |
        v
Add Products
        |
        v
Logout
        |
        v
Login as Hospital
        |
        v
Order Products
        |
        v
Check Order
        |
        v
Run docker-add-stock.sh
        |
        v
Order Approval
        |
        v
Application Successfully Tested
```

---

# Why We Use Docker in this Project?

This application has multiple services.

```text
User Service
Product Service
Order Service
Frontend
```

Instead of manually setting up every service directly on the EC2 instance, we create separate Docker containers.

This makes the application easy to:

- Build
- Run
- Manage
- Deploy
- Test

---

# Why We Use Docker Compose?

We have multiple containers in this project.

Running every container separately will be difficult to manage.

Docker Compose allows us to build and start everything together using one command:

```bash
docker compose up --build -d
```

And we can check all containers using:

```bash
docker compose ps
```

---

# Why We Use MongoDB?

Medical ERP requires databases to store application data.

We created separate databases:

```text
user_db
product_db
order_db
```

So every service can work with its required database.

---

# Why We Use Nginx?

Nginx is used in front of our application services.

Requests can go through Nginx to the required backend service.

Example:

```text
/api/user/      -> User Service

/api/product/   -> Product Service

/api/order/     -> Order Service
```

This is why our health checks are also going through Nginx:

```bash
curl http://localhost/api/user/actuator/health
curl http://localhost/api/product/actuator/health
curl http://localhost/api/order/actuator/health
```

---

# Why We Use .env File?

`.env` file is used to keep environment-specific values separately from application code.

In this project it contains details like:

```text
Database Connection URL
JWT Secret
IP Address
```

We can change these values without changing the main application code.

> **Important:** `.env` should not be pushed to a public GitHub repository if it contains passwords, JWT secrets, or other sensitive values.

---

# Important Points

- MongoDB setup should be completed before application deployment.
- Create 3 databases: `user_db`, `product_db`, and `order_db`.
- MongoDB connection URL should be pasted correctly.
- `.env` file should contain correct DB URLs, JWT secret, and IP address.
- Docker must be installed on the EC2 instance.
- Docker Compose is used to manage all containers.
- Each service has its own Dockerfile.
- `.dockerignore` files are used for required services.
- Nginx configuration is copied into the frontend.
- Check containers using `docker compose ps`.
- Health of all 3 backend services should return `{"status":"UP"}`.
- Run `docker-seed.sh` for organizations and users.
- Test application using both Distributor and Hospital login.
- Run `docker-add-stock.sh` for order approval.
- Finally access the application using EC2 Public IP.

---

# Project Summary

In this project, we deployed a complete **Medical ERP Web Application using Docker on AWS EC2**.

We:

1. Created MongoDB cluster.
2. Created `user_db`, `product_db`, and `order_db`.
3. Created EC2 instance.
4. Installed Docker and Docker Compose.
5. Cloned Medical ERP GitHub repository.
6. Copied Dockerfiles into respective services.
7. Configured Nginx.
8. Added `.dockerignore` files.
9. Configured `docker-compose.yml`.
10. Created `.env` file.
11. Built and started all containers.
12. Checked container status.
13. Verified health endpoints.
14. Bootstrapped organizations and users.
15. Accessed Medical ERP through EC2 Public IP.
16. Tested Distributor product creation.
17. Tested Hospital product ordering.
18. Tested order approval.

Finally, we successfully **deployed and tested a Medical ERP web application using Docker and Docker Compose on AWS EC2**.
````
