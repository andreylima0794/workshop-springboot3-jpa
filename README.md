# 🛒 E-commerce Web Services API

A complete REST API built with **Spring Boot 3** and **JPA/Hibernate** for managing an e-commerce system, including users, products, categories, and orders.

## 📋 About the Project

This project was developed as part of the Java COMPLETE course by Prof. Dr. Nelio Alves, implementing a robust API for an e-commerce system with full CRUD functionality and exception handling.

## 🚀 Features

- ✅ **User Management** - Complete CRUD with validations
- ✅ **Product Catalog** - Organized by categories
- ✅ **Order System** - Status and item control
- ✅ **Payment Processing** - Integration with payment system
- ✅ **Exception Handling** - Standardized error responses
- ✅ **Database** - H2 support (development) with PostgreSQL configuration

## 🛠️ Technologies Used

### Backend

- **Java 17** - Programming language
- **Spring Boot 3** - Main framework
- **Spring Data JPA** - Data access abstraction
- **Hibernate** - ORM (Object-Relational Mapping)
- **Maven** - Dependency management

### Database

- **H2 Database** - In-memory database for development and testing
- **PostgreSQL** - Compatible for production environments

### Environment

- **Local Development** - Optimized setup for study and testing

## 📊 Domain Model

```
User ←→ Order ←→ OrderItem ←→ Product ←→ Category
         ↓
      Payment
```

### Main Entities

- **User**: System users
- **Order**: Placed orders
- **Product**: Available products
- **Category**: Product categories
- **OrderItem**: Items within each order
- **Payment**: Payment information

## ⚙️ Environment Setup

### Prerequisites

- Java 17 or higher
- Maven 3.6+
- IDE of your choice (IntelliJ IDEA, Eclipse, VS Code)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/AndreyLima07/workshop-springboot3-jpa.git
cd workshop-springboot3-jpa
```

2. **Configure the database**

   The project uses H2 Database by default:

   ```properties
   spring.profiles.active=test
   ```

   For production environment (PostgreSQL):

   ```properties
   spring.profiles.active=dev
   ```

3. **Run the application**

```bash
mvn spring-boot:run
```

4. **Access the application**
   - API: `http://localhost:8080`
   - H2 Console: `http://localhost:8080/h2-console`
     - JDBC URL: `jdbc:h2:mem:testdb`
     - Username: `sa`
     - Password: *(leave blank)*

## 🗄️ Database Configuration

### Test Profile (H2)

```properties
# application-test.properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=sa
spring.datasource.password=
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

### Development Profile (PostgreSQL)

```properties
# application-dev.properties
spring.datasource.url=jdbc:postgresql://localhost:5432/springboot_course
spring.datasource.username=postgres
spring.datasource.password=1234567
spring.jpa.hibernate.ddl-auto=update
```

## 📡 API Endpoints

| Method | Endpoint           | Description              |
| ------ | ------------------ | ------------------------ |
| GET    | `/users`           | List all users           |
| GET    | `/users/{id}`      | Find user by ID          |
| POST   | `/users`           | Create new user          |
| PUT    | `/users/{id}`      | Update user              |
| DELETE | `/users/{id}`      | Delete user              |
| GET    | `/products`        | List all products        |
| GET    | `/products/{id}`   | Find product by ID       |
| GET    | `/categories`      | List all categories      |
| GET    | `/categories/{id}` | Find category by ID      |
| GET    | `/orders`          | List all orders          |
| GET    | `/orders/{id}`     | Find order by ID         |

## 📝 Usage Examples

### Create User

```json
POST /users
{
  "name": "John Silva",
  "email": "john@email.com",
  "phone": "11999999999",
  "password": "123456"
}
```

### Update User

```json
PUT /users/1
{
  "name": "John Santos",
  "email": "john.santos@email.com",
  "phone": "11888888888"
}
```

## 🚨 Exception Handling

The API implements a robust exception handling system:

- **ResourceNotFoundException** - Resource not found (404)
- **DatabaseException** - Integrity violation (400)
- **EntityNotFoundException** - Entity not found for update (404)

All exceptions return a standardized response:

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "status": 404,
  "error": "Resource not found",
  "message": "Entity not found",
  "path": "/users/999"
}
```

## 📂 Project Structure

```
src/main/java/
├── entities/          # JPA entities
├── repositories/      # Data access interfaces
├── services/          # Business logic
├── resources/         # REST controllers
├── config/            # Configurations
└── exceptions/        # Exception handling
```

## 🌐 Running Locally

### How to test the API

1. **Start the application**

```bash
mvn spring-boot:run
```

2. **Access the H2 console**

   - URL: `http://localhost:8080/h2-console`
   - View the automatically seeded data

3. **Test the endpoints**
   - Use Postman, Insomnia, or curl
   - Base URL: `http://localhost:8080`

### curl test examples

```bash
# List users
curl -X GET http://localhost:8080/users

# Find user by ID
curl -X GET http://localhost:8080/users/1

# Create new user
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Silva","email":"john@email.com","phone":"11999999999","password":"123456"}'
```

## 📈 Upcoming Features

- [ ] JWT authentication system
- [ ] Bean Validation validations
- [ ] Pagination and filters
- [ ] Swagger/OpenAPI documentation
- [ ] Unit and integration tests
- [ ] Deploy to a free platform (Railway, Render)
- [ ] Redis caching
- [ ] Docker containerization

## 👨‍💻 Author

**Andrey Felipe de Lima**

- GitHub: [@andreylima0794](https://github.com/andreylima0794)
- LinkedIn: [Andrey Felipe de Lima](https://www.linkedin.com/in/andrey-felipe-de-lima/)
- Email: andreylima@alunos.utfpr.edu.br

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgements

- Prof. Dr. Nelio Alves for the excellent course
- DevSuperior for the teaching methodology
- The Spring Boot community for their contributions

---

⭐ **If this project helped you, leave a star!**