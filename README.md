🌱 Sugarcane Supply Tracker
A Spring Boot REST API that helps cooperative sugar factories manage the sugarcane supply process — from farmer cane registration and harvest scheduling to weighbridge records and farmer payment summaries.
✨ Features
- Authentication and authorization: JWT-based authentication with FARMER, TRANSPORTER, and ADMIN roles.
- Farmer and cane registration: Farmers can register cane plots with survey number, area, variety, plantation date, and expected tonnes.
- Harvest scheduling: Admins assign harvest dates while the application enforces the configured daily slot limit.
- Weighbridge management: Transporters record gross and tare weights for truck loads; net weight is calculated automatically.
- Payment summaries: Calculates payment from total net tonnes, FRP per tonne, and harvest/transport deductions.
- Validation and error handling: Request validation and centralized JSON exception responses.
- API documentation: Swagger UI / OpenAPI.
- Testing and CI: JUnit 5, Mockito, and a GitHub Actions workflow.
- Container support: Dockerfile and Docker Compose configuration.
🧰 Tech Stack
Area	Technology
Language	Java 17
Backend framework	Spring Boot 3.2.5
Security	Spring Security, JWT (JJWT)
Database	MySQL 8
Persistence	Spring Data JPA, Hibernate
API	REST
API documentation	Springdoc OpenAPI / Swagger UI
Testing	JUnit 5, Mockito
Build tool	Maven
Containers / CI	Docker, Docker Compose, GitHub Actions


🏗️ Project Structure
src/
├── main/
│   ├── java/com/sharvari/sugarcane/
│   │   ├── config/       # Data seeding and OpenAPI configuration
│   │   ├── controller/  # REST API controllers
│   │   ├── dto/         # Request and response DTOs
│   │   ├── exception/   # API exceptions and global handler
│   │   ├── model/       # JPA entities and enums
│   │   ├── repository/  # Spring Data repositories
│   │   ├── security/    # JWT and Spring Security components
│   │   └── service/     # Application business logic
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/sharvari/sugarcane/service/
        ├── HarvestServiceTest.java
        ├── PaymentServiceTest.java
        └── WeighbridgeServiceTest.java
🚀 Getting Started
Prerequisites
For local execution, install:
- Java Development Kit (JDK) 17
- Maven 3.8+
- MySQL 8
Option 1: Run with Docker Compose
From the project root, run:
docker compose up --build
Docker Compose starts MySQL and the Spring Boot application. The database container is exposed on host port 3307, and the API is exposed on port 8080.

To stop the containers:
docker compose down
To stop and also remove the database volume:
docker compose down -v
docker compose down -v permanently removes the MySQL data stored in the Compose volume.

Option 2: Run locally
1. Start MySQL 8.
2. Create a database named sugarcane_db, or allow the configured JDBC URL to create it.
3. Check the database username and password in src/main/resources/application.properties.
4. From the project root, run:
mvn spring-boot:run
The default local database configuration uses localhost:3306, username root, and password root. Change these values for your own environment.
Configuration
The application supports these environment variables:
Variable	Purpose	Default
DB_URL	JDBC connection URL	jdbc:mysql://localhost:3306/sugarcane_db...
DB_USERNAME	Database username	root
DB_PASSWORD	Database password	root
JWT_SECRET	Base64-encoded JWT signing secret	Demo value in properties


Security note: The values in this repository are for local development/demo use only. Before deploying or publishing a production instance, replace demo database credentials and the JWT secret with private environment variables. Never commit real passwords, tokens, or production secrets.
🔐 Demo Admin Account
On first startup, the application seeds this administrator account if it does not already exist:
Email	Password
admin@factory.com	Admin@123


This is a demo credential. Change or replace it before using the application outside a local demo environment. Farmers and transporters can register through the public registration endpoint; admin self-registration is not permitted.
📚 API Documentation
After starting the application, open:
- Swagger UI: http://localhost:8080/swagger-ui.html
- OpenAPI JSON: http://localhost:8080/v3/api-docs
🔌 API Endpoints
Method	Endpoint	Access	Description
POST	/api/auth/register	Public	Register as FARMER or TRANSPORTER
POST	/api/auth/login	Public	Login and receive a JWT
POST	/api/registrations	FARMER	Register a sugarcane plot
GET	/api/registrations/my	FARMER	View own registered plots
GET	/api/registrations?status=	ADMIN	View registrations, optionally filtered by status
POST	/api/harvest-slots	ADMIN	Schedule a harvest
GET	/api/harvest-slots?date=YYYY-MM-DD	ADMIN, TRANSPORTER	View the harvest plan for a date
POST	/api/weighbridge	TRANSPORTER	Record a truck weighbridge entry
GET	/api/weighbridge/registration/{id}	ADMIN, TRANSPORTER	View weighbridge entries for a registration
GET	/api/payments/my	FARMER	View own payment summaries
GET	/api/payments/registration/{id}	ADMIN	View payment summary for a registration


Use Swagger UI to inspect request fields and response schemas.
💰 Payment Calculation
The application calculates payment using the following logic:
Net weight per truck (kg) = Gross weight - Tare weight
Total net tonnes           = Sum of net truck weights / 1000
Gross amount               = Total net tonnes × FRP per tonne
Deduction                  = Total net tonnes × deduction per tonne
Net payable                = Gross amount - Deduction
The sample FRP and deduction rates are configured in application.properties:
- factory.frp-per-tonne
- factory.harvest-transport-deduction-per-tonne
These are sample values and should be updated to match the applicable factory rates and season. Monetary calculations use BigDecimal.
🧪 Run Tests
Run the unit tests with:
mvn test
🔄 Example Workflow
1. A farmer registers an account.
2. The farmer logs in and receives a JWT.
3. The farmer registers a sugarcane plot.
4. An admin schedules the plot for harvest.
5. A transporter records one or more truck loads at the weighbridge.
6. The farmer checks the payment summary.
For request examples and sample JSON payloads, use the Swagger documentation or inspect the controller DTOs in the source code.
🛣️ Possible Future Enhancements
- React dashboards for farmers, transporters, and administrators.
- Downloadable PDF farmer payment slips.
- SMS notifications when harvest dates are assigned.
- Sugar recovery percentage-based rate calculation.
- Pagination for administrative listing endpoints.
- Integration tests using Testcontainers.
👩‍💻 Author
Sharvari Jadhav
If you find this project useful, feel free to ⭐ the repository.
