🛒 Retail Ordering System (Microservices Architecture)

A Spring Boot based Retail Ordering System built using Microservices architecture with:

🧩 Eureka Service Discovery

🔗 OpenFeign for inter-service communication

🗄 MySQL database

📧 Email notification system

🛍 Buyer & Seller Services

🚀 Architecture Overview
                Client (Postman / Frontend)
                          |
                   Eureka Server
                     (Port 8761)
                    /          \
         Buyer Service        Seller Service
           (Port 8081)          (Port 8082)
               |                    |
           buyer_db             seller_db
🏗 Microservices
1️⃣ Eureka Server

Service registry

All services register here

Port: 8761

2️⃣ Seller Service

Add products

Manage inventory

Receive orders

Update stock automatically

Send email confirmation

Calculate total sales

3️⃣ Buyer Service

Browse products

Check product availability

Place order

Track orders

Calculate total amount spent

🛠 Technologies Used

Java 17

Spring Boot

Spring Data JPA

Spring Cloud Eureka

OpenFeign

MySQL

Lombok

Java Mail Sender

🗄 Database Setup

Create databases in MySQL:

CREATE DATABASE seller_db;
CREATE DATABASE buyer_db;

Update application.properties in both services:

spring.datasource.url=jdbc:mysql://localhost:3306/seller_db
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
⚙️ How to Run the Project
Step 1️⃣ Start MySQL

Make sure MySQL is running.

Step 2️⃣ Run Eureka Server
cd eureka-server
mvn spring-boot:run

Open:

http://localhost:8761
Step 3️⃣ Run Seller Service
cd seller-service
mvn spring-boot:run
Step 4️⃣ Run Buyer Service
cd buyer-service
mvn spring-boot:run

Both services should be visible in Eureka Dashboard.

📡 API Endpoints
🛍 Seller Service
Add Product
POST /seller/product
Get All Products
GET /seller/products
Check Availability
GET /seller/check?productId=1&qty=2
Create Order
POST /seller/order?productId=1&qty=2&email=test@gmail.com
🛒 Buyer Service
Browse Products
GET /buyer/products
Place Order
POST /buyer/order?productId=1&qty=2&email=test@gmail.com
Track Orders
GET /buyer/orders
Total Amount Spent
GET /buyer/total
🔄 Order Flow

Buyer browses products

Buyer checks availability

Buyer places order

Seller updates inventory

Seller sends confirmation email

Buyer saves order locally

✉ Email Configuration

Update Seller Service application.properties:

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

⚠ Use Gmail App Password (not your actual password).

📌 Key Features

✔ Microservices Architecture
✔ Service Discovery (Eureka)
✔ Inter-Service Communication (Feign)
✔ Inventory Management
✔ Order Tracking
✔ Email Notification
✔ Separate Databases per Service
✔ Loose Coupling using DTO

📈 Future Enhancements

JWT Authentication

API Gateway

Cart Management

Payment Integration

Docker & Kubernetes Deployment

Resilience4j Circuit Breaker

👨‍💻 Author

Himanshu Paswan
B.Tech – Data Science
Galgotias University

📄 License

This project is for educational purposes.
