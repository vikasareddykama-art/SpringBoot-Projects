# 🚌 Bus Travel Booking Management System

A full-stack **Bus Travel Booking Management System** developed using **Java, Spring Boot, MySQL, HTML5, CSS3, Bootstrap 5, and Vanilla JavaScript**.

The application provides REST APIs for managing bus ticket bookings, tracking passengers, managing travel routes, and generating booking reports. It also includes a responsive dashboard that communicates with the backend using JavaScript Fetch API.

---

## 🌐 Live Demo

**Experience the deployed application here:**

🔗 [Bus Travel Booking – Live Application](https://springboot-projects-production-2b543d46.up.railway.app/)

**Deployment Platform:** Render / Railway

---

## 🚀 Features

- Create new bus ticket bookings.
- View all passenger bookings.
- Retrieve a booking using its ID.
- Update existing booking details.
- Cancel bookings with confirmation.
- Search bookings by:
  - Source and destination.
  - Travel date.
  - Passenger name.
- Automatically calculate and display booking statistics.
- Display total bookings and fare collected.
- Track the number of buses booked.
- Display passengers travelling today.
- Validate booking details on both frontend and backend.
- Prevent duplicate seat bookings for the same bus and travel date.
- Store booking information in a MySQL database.
- Responsive dashboard using Bootstrap 5.
- Dynamic frontend-backend communication using Fetch API.
- Handle invalid requests with appropriate error responses.

---

## 🛠️ Technologies Used

### Backend
- Java 17
- Spring Boot 3.3.5
- Spring Web
- Spring Data JPA
- Hibernate
- Bean Validation
- Maven

### Frontend
- HTML5
- CSS3
- Bootstrap 5
- Vanilla JavaScript
- Fetch API

### Database
- MySQL 8
- MySQL Workbench

### Development Tools
- IntelliJ IDEA / Eclipse
- Postman
- Git
- GitHub

---

## 🏗️ Project Architecture

The application follows a **four-layer architecture** to maintain separation of concerns, modularity, and maintainability.

```text
          Client / Frontend
                  |
                  v
          Controller Layer
                  |
                  v
            Service Layer
                  |
                  v
          Repository Layer
                  |
                  v
             Entity Layer
                  |
                  v
            MySQL Database
```

### Architecture Components

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and REST API endpoints. |
| Service | Implements business logic, validation, and booking operations. |
| Repository | Performs database operations using Spring Data JPA. |
| Entity | Represents booking data and maps it to the MySQL table. |

### Project Structure

```text
bus-booking-system/
│
├── database/
│   └── bus_booking_db.sql
│
├── postman/
│   └── BusBooking.postman_collection.json
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/busbooking/
│       │       ├── controller/
│       │       │   └── BusBookingController.java
│       │       ├── service/
│       │       │   ├── BusBookingService.java
│       │       │   └── BusBookingServiceImpl.java
│       │       ├── repository/
│       │       │   └── BusRepository.java
│       │       ├── entity/
│       │       │   └── BusBooking.java
│       │       ├── dto/
│       │       │   └── BusBookingDTO.java
│       │       ├── exception/
│       │       ├── config/
│       │       └── BusBookingApplication.java
│       │
│       └── resources/
│           ├── static/
│           │   ├── css/
│           │   │   └── style.css
│           │   ├── js/
│           │   │   └── app.js
│           │   └── index.html
│           │
│           └── application.properties
│
├── screenshots/
│   ├── 01-dashboard-search.png
│   └── 02-bookings-table.png
│
├── .gitignore
├── pom.xml
└── README.md
```

---

## 🗄️ Database Configuration

**Database:** `bus_booking_db`

**Table:** `BusBookings`

The application uses MySQL for persistent data storage and Spring Data JPA for database operations.

### Database Setup

Create the database in MySQL:

```sql
CREATE DATABASE bus_booking_db;
```

Select the database:

```sql
USE bus_booking_db;
```

Verify the generated table:

```sql
SHOW TABLES;

DESCRIBE BusBookings;
```

### Table Structure

| Column | Data Type | Constraint |
|---|---|---|
| BookingID | INT | Primary Key, Auto Increment |
| PassengerName | VARCHAR(100) | NOT NULL |
| BusNumber | VARCHAR(20) | NOT NULL |
| Source | VARCHAR(50) | NOT NULL |
| Destination | VARCHAR(50) | NOT NULL |
| TravelDate | DATE | NOT NULL |
| SeatNumber | INT | NOT NULL |
| TicketFare | DECIMAL(10,2) | NOT NULL |

The primary key is automatically generated. A unique constraint prevents duplicate seat bookings for the same bus and travel date.

---

## ⚙️ Application Configuration

Configure the database connection in:

`src/main/resources/application.properties`

Set the MySQL database credentials using your application configuration.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bus_booking_db?createDatabaseIfNotExist=true
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:root}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8080
```

**Important:**

- Ensure that your MySQL server is running.
- Configure the correct MySQL username and password.
- Do not commit database passwords or sensitive credentials to GitHub.

---

## 💺 Booking Management

The application manages passenger bookings with the following information:

- Passenger name
- Bus number
- Source
- Destination
- Travel date
- Seat number
- Ticket fare

### Booking Rules

- Booking ID is automatically generated.
- Travel date must be today or a future date.
- Seat number must be between 1 and 50.
- Source and destination must be different.
- Ticket fare must be greater than zero.
- The same seat cannot be booked twice on the same bus for the same travel date.
- Different buses can use the same seat number.

---

## 🔗 REST API Documentation

**Base URL (Local):**

```text
http://localhost:8080/api/v1/bus-bookings
```

### 1. Booking CRUD Operations

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/bus-bookings` | Retrieve all bookings |
| GET | `/api/v1/bus-bookings/{id}` | Retrieve booking by ID |
| POST | `/api/v1/bus-bookings` | Create a new booking |
| PUT | `/api/v1/bus-bookings/{id}` | Update an existing booking |
| DELETE | `/api/v1/bus-bookings/{id}` | Cancel a booking |

### 2. Booking Report Operations

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/bus-bookings/reports/route?source=Mysore&dest=Bangalore` | Generate report by route |
| GET | `/api/v1/bus-bookings/reports/date?travelDate=2026-12-10` | Generate report by travel date |
| GET | `/api/v1/bus-bookings/reports/passenger?passengerName=Rahul` | Generate report by passenger |

### 3. Sample JSON Request

**POST – Create Booking**

```json
{
  "passengerName": "Rahul",
  "busNumber": "KA-09-9999",
  "source": "Mysore",
  "destination": "Bangalore",
  "travelDate": "2026-12-10",
  "seatNumber": 14,
  "ticketFare": 250.00
}
```

**Sample JSON Response**

```json
{
  "bookingId": 9,
  "passengerName": "Rahul",
  "busNumber": "KA-09-9999",
  "source": "Mysore",
  "destination": "Bangalore",
  "travelDate": "2026-12-10",
  "seatNumber": 14,
  "ticketFare": 250.00
}
```

---

## ✅ Validation and Error Handling

The application implements validation on both frontend and backend to maintain data integrity.

### Frontend Validation

- Passenger name is required.
- Bus number is required.
- Source and destination must be different.
- Travel date cannot be in the past.
- Seat number must be between 1 and 50.
- Ticket fare must be greater than zero.

### Backend Validation

- Validates required booking fields.
- Checks for duplicate seat bookings.
- Validates travel dates and seat numbers.
- Validates ticket fare.
- Handles missing booking records.
- Returns appropriate error responses.

### HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 OK | Request completed successfully |
| 201 Created | New booking created successfully |
| 204 No Content | Booking deleted successfully |
| 400 Bad Request | Invalid booking details |
| 404 Not Found | Booking not found |

---

## ▶️ How to Run the Project Locally

### Prerequisites

Install the following software:

- Java JDK 17 or newer
- Maven 3.9+
- MySQL Server 8
- IntelliJ IDEA or Eclipse
- Git
- Postman

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

Open the cloned project in IntelliJ IDEA or Eclipse.

Allow Maven to download and configure the required dependencies.

### Step 3: Configure MySQL

1. Start your MySQL server.
2. Create the database `bus_booking_db`, or allow the application to create it automatically.
3. Configure your MySQL username and password.
4. Set the database environment variables if required.

### Step 4: Run the Spring Boot Application

Run the main application class:

```text
BusBookingApplication.java
```

Or execute:

```bash
mvn spring-boot:run
```

The backend starts at:

```text
http://localhost:8080
```

### Step 5: Open the Frontend

Open the following URL in your browser:

```text
http://localhost:8080/
```

The Bus Travel Booking Management dashboard will be displayed.

---

## 📸 Project Screenshots

### 1. Bus Booking Dashboard and Search

The dashboard displays booking statistics, fare collection, and passenger search options.

![Bus Booking Dashboard](busbooking/Screenshot/Bus-Booking-Dashboard-and-Search.png)

### 2. Passenger Bookings Table

Displays all passenger booking details, including booking ID, passenger name, bus number, source, destination, travel date, seat number, and ticket fare.

![Bus Booking Table](busbooking/Screenshot/02-Passenger-Bookings-Table.png)

---

## 🧪 API Testing

The REST APIs can be tested using Postman.

The project includes a Postman collection containing 15 ready-made requests.

Testing includes:

- Create booking.
- Retrieve all bookings.
- Retrieve booking by ID.
- Update booking.
- Cancel booking.
- Search by route.
- Search by travel date.
- Search by passenger.
- Duplicate seat validation.
- Invalid booking validation.
- Booking not found responses.

---

## 👨‍💻 Developer

**Vikasareddy kama**

Computer Science and Engineering

- GitHub: [Vikasareddykama-art]([https://github.com/vikasareddykama-art])
- LinkedIn: [Vikasareddy kama]([https://www.linkedin.com/in/vikasareddy-kama/])

---

## 📌 Project Information

| Category | Details |
|---|---|
| Project Name | Bus Travel Booking Management System |
| Project Type | Full-Stack REST API Mini Project |
| Backend | Java Spring Boot 3.3.5 |
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript |
| Database | MySQL 8 |
| ORM | Hibernate / Spring Data JPA |
| Architecture | Four-Layer Architecture |
| API Style | RESTful APIs |
| Build Tool | Maven |
| Deployment | Add your deployment platform |

---

⭐ If you find this project useful, feel free to explore the repository and the live application.
