# JWT_Authorization

Spring Boot 3.x REST API for JWT authentication and role-based authorization with Spring Security 6, Spring Data JPA, MySQL, Lombok, Validation, and global exception handling.

## Technologies Used

- Java 17
- Spring Boot 3.x
- Spring Security 6
- Spring Data JPA
- MySQL
- JSON Web Token using `io.jsonwebtoken:jjwt`
- Lombok
- Jakarta Bean Validation
- Maven
- Swagger UI / OpenAPI with Springdoc

## Setup Instructions

1. Install Java 17, Maven, and MySQL.
2. Start MySQL locally.
3. Confirm the database credentials in `src/main/resources/application.properties`.
4. Run the application:

```bash
mvn spring-boot:run
```

The application starts on `http://localhost:8080`.

Swagger UI is available at:

```text
http://localhost:8080/swagger-ui/index.html
```

## Database Configuration

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/jwt_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

JPA creates the `jwt_db` database if needed and creates or updates tables on startup.

An initial admin user is created automatically if it does not exist:

```text
Username: admin
Email: admin@gmail.com
Password: admin123
Role: ADMIN
```

## API Endpoints

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Public | Register a user |
| POST | `/api/auth/login` | Public | Authenticate and receive JWT |
| GET | `/api/users/profile` | USER, ADMIN | Get logged-in user profile |
| GET | `/api/admin/users` | ADMIN | Get all users |
| DELETE | `/api/admin/users/{id}` | ADMIN | Delete a user |

## JWT Usage

For protected endpoints, send the token returned from login in the `Authorization` header:

```http
Authorization: Bearer <token>
```

Tokens expire after 24 hours.

## Swagger Testing

1. Start the application.
2. Open `http://localhost:8080/swagger-ui/index.html`.
3. Use `POST /api/auth/register` to create a user.
4. Use `POST /api/auth/login` to get a JWT token.
5. Click `Authorize`.
6. Paste only the JWT token value. Swagger adds `Bearer` automatically.
7. Test protected user and admin endpoints.

## Sample Requests and Responses

### Register

Postman:

- Method: `POST`
- URL: `http://localhost:8080/api/auth/register`
- Headers: `Content-Type: application/json`
- Body:

```json
{
  "username": "john",
  "email": "john@example.com",
  "password": "password123",
  "role": "USER"
}
```

Sample response:

```json
{
  "message": "User registered successfully"
}
```

### Login

Postman:

- Method: `POST`
- URL: `http://localhost:8080/api/auth/login`
- Headers: `Content-Type: application/json`
- Body:

```json
{
  "username": "john",
  "password": "password123"
}
```

Sample response:

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### Access User Endpoint

Postman:

- Method: `GET`
- URL: `http://localhost:8080/api/users/profile`
- Authorization: Bearer Token
- Token: paste the JWT from login

Sample response:

```json
{
  "id": 1,
  "username": "john",
  "email": "john@example.com",
  "role": "USER"
}
```

### Access Admin Endpoint

Login using:

```json
{
  "username": "admin",
  "password": "admin123"
}
```

Postman:

- Method: `GET`
- URL: `http://localhost:8080/api/admin/users`
- Authorization: Bearer Token
- Token: paste the admin JWT from login

Sample response:

```json
[
  {
    "id": 1,
    "username": "admin",
    "email": "admin@gmail.com",
    "role": "ADMIN"
  },
  {
    "id": 2,
    "username": "john",
    "email": "john@example.com",
    "role": "USER"
  }
]
```

### Delete User

Postman:

- Method: `DELETE`
- URL: `http://localhost:8080/api/admin/users/2`
- Authorization: Bearer Token
- Token: paste the admin JWT from login

Sample response:

```json
{
  "message": "User deleted successfully"
}
```

## Error Response Format

```json
{
  "timestamp": "2026-06-16T10:30:00.000",
  "message": "User not found with id: 99",
  "status": 404
}
```
