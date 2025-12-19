The Alumni Association Platform for Institute is a full-stack web-based application designed to manage alumni records, student–alumni interactions, and placement-related activities in a centralized system. The platform enables secure authentication, role-based access control, alumni profile management, job postings, and administrative oversight. Built using React (Vite) for the frontend and Spring Boot for the backend, the system follows a RESTful client–server architecture with MySQL as the persistent data store.

System Architecture

Frontend: React.js (Vite)
Backend: Spring Boot (REST API)
Database: MySQL

Authentication: JWT-based authentication

Architecture Style: Client–Server (RESTful)

Hardware Requirements

Component	Minimum Requirement
Processor	Intel i5 / AMD Ryzen 5 or higher
RAM	8 GB (16 GB recommended)
Storage	10 GB free disk space
Network	Stable Internet connection
OS	Windows 10+, macOS, or Linux

Software Requirements

🔹 Backend
Software	Version
Java (JDK)	17
Spring Boot	3.3.4
Maven	3.9+
MySQL Server	8.0+
IDE	IntelliJ IDEA / Eclipse / VS Code

🔹 Frontend
Software	Version
Node.js	18+
npm	9+
Vite	5+
React	19.1.1
Axios	1.12.2
Tailwind CSS	4.1.16

📂 Project Structure
College-Alumni-Placement-Management-System/
│
├── BackEnd/
│   ├── src/main/java/com/ATME/College/Alumni/
│   ├── src/main/resources/
│   │   └── application.properties
│   ├── pom.xml
│   └── mvnw
│
├── FontEnd/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── System Arc/
└── README.md

🔐 Backend Configuration
Database Configuration (application.properties)
spring.datasource.url=jdbc:mysql://localhost:3306/alumni_db
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

JWT Configuration
jwt.secret=your_super_long_and_complex_secret_key_for_atme_alumni_system_2025!
jwt.expiration=86400000

▶️ How the Project Works (Step-by-Step)
1️⃣ User Access

Users access the system via the React frontend

Roles include Admin, Alumni, and Student

2️⃣ Authentication

User logs in with credentials

Backend validates credentials

JWT token is generated and returned

Token is stored on the client side for secured API access

3️⃣ Alumni Management

Alumni can:

Register and update profiles

View job postings

Track placement status

4️⃣ Placement Management

Admin can:

Add placement drives

Post job opportunities

View placement statistics

5️⃣ Database Interaction

Spring Data JPA handles ORM

Hibernate auto-creates/updates tables

MySQL stores user, alumni, and placement data

6️⃣ Frontend–Backend Communication

Axios handles HTTP requests

REST APIs exchange JSON data

Secured endpoints require JWT authentication

🚀 How to Run the Project
🔹 Backend Setup
cd BackEnd
./mvnw spring-boot:run


Backend runs at:

http://localhost:8080

🔹 Frontend Setup
cd FontEnd
npm install
npm run dev


Frontend runs at:

http://localhost:5173

🧪 Testing

Backend APIs can be tested using Postman

Frontend tested via browser interaction

Database validation via MySQL Workbench

🔒 Security Features

JWT-based authentication

Role-based access control

Password encryption

Protected REST endpoints

📈 Future Enhancements

Email notifications

Resume upload and verification

Analytics dashboard

Cloud deployment (AWS / Azure)

Mobile application integration

👨‍💻 Developed Using

Java & Spring Boot

React.js & Tailwind CSS

MySQL

REST APIs

JWT Security
