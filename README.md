# Employee Management System

A full-stack CRUD application for managing employee data built with Spring Boot backend and React frontend.

## Features

- **Employee CRUD Operations**: Create, Read, Update, and Delete employee records
- **Authentication & Authorization**: Spring Security with JWT tokens for stateless session management
- **RESTful API Design**: Well-structured API endpoints with proper HTTP status codes
- **Input Validation**: Comprehensive validation and error handling
- **Form Validation**: Client-side and server-side validation
- **Responsive UI**: React Hooks-based responsive user interface
- **Database Management**: MySQL with JPA/Hibernate ORM for entity mapping

## Tech Stack

### Backend
- Java 11+
- Spring Boot 2.7+
- Spring Security
- Spring Data JPA
- Hibernate ORM
- MySQL Database
- JWT (JSON Web Tokens)
- Maven

### Frontend
- React.js 18+
- React Hooks (useState, useEffect)
- Axios for API communication
- React Router
- Bootstrap / Material-UI

## Project Structure

```
employee-management-system/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/employeemanagement/
│   │   │   │   ├── config/
│   │   │   │   │   ├── SecurityConfig.java
│   │   │   │   │   └── JwtConfig.java
│   │   │   │   ├── controller/
│   │   │   │   │   ├── EmployeeController.java
│   │   │   │   │   └── AuthController.java
│   │   │   │   ├── entity/
│   │   │   │   │   ├── Employee.java
│   │   │   │   │   └── User.java
│   │   │   │   ├── repository/
│   │   │   │   │   ├── EmployeeRepository.java
│   │   │   │   │   └── UserRepository.java
│   │   │   │   ├── service/
│   │   │   │   │   ├── EmployeeService.java
│   │   │   │   │   └── AuthService.java
│   │   │   │   ├── security/
│   │   │   │   │   ├── JwtTokenProvider.java
│   │   │   │   │   └── JwtAuthenticationFilter.java
│   │   │   │   ├── exception/
│   │   │   │   │   ├── GlobalExceptionHandler.java
│   │   │   │   │   └── ResourceNotFoundException.java
│   │   │   │   └── EmployeeManagementApplication.java
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   └── pom.xml
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── EmployeeList.jsx
    │   │   ├── AddEmployee.jsx
    │   │   ├── EditEmployee.jsx
    │   │   └── ViewEmployee.jsx
    │   ├── services/
    │   │   └── EmployeeService.js
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## Installation & Setup

### Prerequisites
- Java 11 or higher
- Node.js 14 or higher
- MySQL 8.0 or higher
- Maven 3.6+

### Backend Setup

1. **Clone and navigate**:
```bash
cd backend
```

2. **Configure Database**:
Edit `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

jwt.secret=your_secret_key
jwt.expiration=86400000
```

3. **Build and Run**:
```bash
mvn clean install
mvn spring-boot:run
```

Server will start on `http://localhost:8080`

### Frontend Setup

1. **Install dependencies**:
```bash
cd frontend
npm install
```

2. **Configure API endpoint**:
Create `.env` file:
```
REACT_APP_API_URL=http://localhost:8080/api
```

3. **Start development server**:
```bash
npm start
```

Frontend will run on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login

### Employee Management
- `GET /api/employees` - Get all employees
- `GET /api/employees/{id}` - Get employee by ID
- `POST /api/employees` - Create new employee
- `PUT /api/employees/{id}` - Update employee
- `DELETE /api/employees/{id}` - Delete employee

## Database Schema

```sql
CREATE TABLE employees (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    department VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    role VARCHAR(20) DEFAULT 'USER',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Features Implementation

### Spring Boot Backend

#### 1. Entity Mapping with JPA/Hibernate
```java
@Entity
@Table(name = "employees")
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "first_name", nullable = false)
    private String firstName;

    @Column(name = "email", unique = true, nullable = false)
    private String email;

    // Getters and setters
}
```

#### 2. RESTful Controller
```java
@RestController
@RequestMapping("/api/employees")
@CrossOrigin(origins = "http://localhost:3000")
public class EmployeeController {

    @GetMapping
    public ResponseEntity<List<Employee>> getAllEmployees() {
        return ResponseEntity.ok(employeeService.getAllEmployees());
    }

    @PostMapping
    public ResponseEntity<Employee> createEmployee(@Valid @RequestBody Employee employee) {
        return new ResponseEntity<>(employeeService.saveEmployee(employee), HttpStatus.CREATED);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Employee> updateEmployee(
        @PathVariable Long id,
        @Valid @RequestBody Employee employeeDetails
    ) {
        return ResponseEntity.ok(employeeService.updateEmployee(id, employeeDetails));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteEmployee(@PathVariable Long id) {
        employeeService.deleteEmployee(id);
        return ResponseEntity.noContent().build();
    }
}
```

#### 3. Spring Security with JWT
```java
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.csrf().disable()
            .authorizeRequests()
            .antMatchers("/api/auth/**").permitAll()
            .anyRequest().authenticated()
            .and()
            .sessionManagement()
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS);
    }
}
```

#### 4. Exception Handling
```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            System.currentTimeMillis()
        );
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ValidationException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            ex.getMessage(),
            System.currentTimeMillis()
        );
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }
}
```

### React Frontend

#### 1. Employee Service with Axios
```javascript
import axios from 'axios';

const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:8080/api';

class EmployeeService {
  getAllEmployees() {
    return axios.get(`${API_URL}/employees`);
  }

  getEmployeeById(id) {
    return axios.get(`${API_URL}/employees/${id}`);
  }

  createEmployee(employee) {
    return axios.post(`${API_URL}/employees`, employee);
  }

  updateEmployee(id, employee) {
    return axios.put(`${API_URL}/employees/${id}`, employee);
  }

  deleteEmployee(id) {
    return axios.delete(`${API_URL}/employees/${id}`);
  }
}

export default new EmployeeService();
```

#### 2. React Component with Hooks
```javascript
import React, { useState, useEffect } from 'react';
import EmployeeService from '../services/EmployeeService';

function EmployeeList() {
  const [employees, setEmployees] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchEmployees();
  }, []);

  const fetchEmployees = async () => {
    try {
      const response = await EmployeeService.getAllEmployees();
      setEmployees(response.data);
      setLoading(false);
    } catch (error) {
      console.error('Error fetching employees:', error);
      setLoading(false);
    }
  };

  const deleteEmployee = async (id) => {
    if (window.confirm('Are you sure?')) {
      try {
        await EmployeeService.deleteEmployee(id);
        fetchEmployees();
      } catch (error) {
        console.error('Error deleting employee:', error);
      }
    }
  };

  return (
    <div>
      {/* UI code */}
    </div>
  );
}

export default EmployeeList;
```

## Deployment

### Backend Deployment
- Package as JAR: `mvn clean package`
- Deploy to AWS EC2, Heroku, or any Java hosting platform
- Use AWS RDS or managed MySQL for production database

### Frontend Deployment
- Build: `npm run build`
- Deploy to Netlify, Vercel, or AWS S3 + CloudFront

## Testing

### Backend
```bash
mvn test
```

### Frontend
```bash
npm test
```

## Security Features

1. **JWT Authentication**: Stateless token-based authentication
2. **Password Encryption**: BCrypt password hashing
3. **CORS Configuration**: Secure cross-origin requests
4. **Input Validation**: @Valid annotations and custom validators
5. **SQL Injection Prevention**: JPA parameterized queries
6. **Exception Handling**: Global exception handler

## Git Repository Setup

```bash
cd employee-management-system
git init
git add .
git commit -m "Initial commit: Employee Management System

Features:
- Full-stack CRUD application
- Spring Boot backend with MySQL
- React frontend with Hooks
- JWT authentication with Spring Security
- RESTful API design
- Exception handling and validation
- Responsive UI with form validation"

# git remote add origin <your-repo-url>
# git push -u origin main
```

## License

MIT

## Author

Sridhar Palanivel
- Email: psridharofficial@gmail.com
- LinkedIn: [linkedin.com/in/sridhar-palanivel](https://linkedin.com/in/sridhar-palanivel)
