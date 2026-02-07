# Hibernate 9 Development Project

A Java application demonstrating Hibernate/JPA entity relationships and persistence using Jakarta Persistence API (JPA) with Hibernate 6.6.

## Overview

This project implements a school management system with entities for Teachers, Courses, Regions, and Teacher additional information. It showcases various JPA relationship types including One-to-One, One-to-Many, and Many-to-Many relationships.

## Technologies

- **Java 21** - Programming language
- **Maven** - Build and dependency management
- **Hibernate 6.6.41** - JPA implementation
- **Jakarta Persistence API** - Java persistence standard
- **Lombok 1.18.42** - Reduces boilerplate code
- **MySQL 9.5.0** - Database (PostgreSQL configuration also available)

## Prerequisites

- Java Development Kit (JDK) 21 or higher
- Apache Maven 3.6+ 
- MySQL Server 8.0+ (or PostgreSQL for alternative configuration)
- IDE with Lombok support (IntelliJ IDEA, Eclipse, VS Code)

## Project Structure

```
hiber9dev2/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── gr/aueb/cf/
│   │   │       ├── App.java                    # Main application class
│   │   │       ├── enums/
│   │   │       │   ├── GenderType.java         # Gender enumeration
│   │   │       │   └── LessonType.java         # Course type enumeration
│   │   │       └── model/
│   │   │           ├── Teacher.java            # Teacher entity
│   │   │           ├── Course.java             # Course entity
│   │   │           ├── Region.java             # Region entity
│   │   │           └── TeacherMoreInfo.java    # Teacher additional info entity
│   │   └── resources/
│   │       └── META-INF/
│   │           └── persistence.xml             # JPA persistence configuration
│   └── test/
│       └── java/
│           └── gr/aueb/cf/
│               └── AppTest.java                # Unit tests
├── pom.xml                                     # Maven configuration
└── README.md                                   # This file
```

## Entity Relationships

### Teacher Entity
- **One-to-Many** with Region (Many Teachers belong to one Region)
- **Many-to-Many** with Course (Teachers can teach multiple Courses)
- **One-to-One** with TeacherMoreInfo (Additional teacher information)
- Contains: `id`, `uuid`, `firstname`, `lastname`, `active`, `region`, `courses`, `moreInfo`

### Course Entity
- **Many-to-Many** with Teacher (Courses can have multiple Teachers)
- Contains: `id`, `title`, `comments`, `lessonType`, `teachers`

### Region Entity
- **One-to-Many** with Teacher (One Region has many Teachers)
- Contains: `id`, `title`, `teachers`

### TeacherMoreInfo Entity
- **One-to-One** with Teacher
- Contains: `id`, `dateOfBirth`, `gender`

## Configuration

### Database Configuration

The database connection is configured in `src/main/resources/META-INF/persistence.xml`.

**Current Configuration (MySQL):**
- Database: `hiber9dev2`
- Host: `localhost:3306`
- Username: `stefanos2`
- Password: `Codingfactory1!`
- Schema update: `update` (auto-creates/updates tables)

**⚠️ Security Note:** Database credentials are currently hardcoded. For production, use environment variables or external configuration files.

### Hibernate Settings

- `hibernate.show_sql`: `true` - Displays SQL queries in console
- `hibernate.format_sql`: `true` - Formats SQL output
- `hibernate.hbm2ddl.auto`: `update` - Automatically updates database schema

## Setup Instructions

1. **Clone or download the project**

2. **Create the database:**
   ```sql
   CREATE DATABASE hiber9dev2;
   ```

3. **Update database credentials** in `src/main/resources/META-INF/persistence.xml`:
   ```xml
   <property name="hibernate.connection.url" value="jdbc:mysql://localhost:3306/hiber9dev2?serverTimezone=UTC" />
   <property name="hibernate.connection.username" value="YOUR_USERNAME" />
   <property name="hibernate.connection.password" value="YOUR_PASSWORD" />
   ```

4. **Build the project:**
   ```bash
   mvn clean compile
   ```

5. **Run the application:**
   ```bash
   mvn exec:java -Dexec.mainClass="gr.aueb.cf.App"
   ```

## Building and Testing

### Compile
```bash
mvn clean compile
```

### Run Tests
```bash
mvn test
```

### Package
```bash
mvn package
```

### Install to Local Repository
```bash
mvn install
```

## Usage Examples

### Creating Entities

```java
// Create a Region
Region region = new Region("Athens");

// Create a Teacher
Teacher teacher = Teacher.builder()
    .firstname("John")
    .lastname("Doe")
    .active(true)
    .region(region)
    .build();

// Create a Course
Course course = new Course();
course.setTitle("Java Programming");
course.setLessonType(LessonType.THEORY);

// Associate Teacher with Course
teacher.addCourse(course);
```

### Using EntityManager

```java
EntityManagerFactory emf = Persistence.createEntityManagerFactory("schoolPU");
EntityManager em = emf.createEntityManager();

EntityTransaction transaction = em.getTransaction();
transaction.begin();

// Persist entities
em.persist(region);
em.persist(teacher);
em.persist(course);

transaction.commit();
em.close();
emf.close();
```

## Features

- ✅ JPA Entity relationships (One-to-One, One-to-Many, Many-to-Many)
- ✅ Lombok annotations for reduced boilerplate
- ✅ UUID-based entity identification
- ✅ Bidirectional relationship management
- ✅ Lazy loading for performance
- ✅ Cascade operations
- ✅ Automatic schema generation

## Future Improvements

- [ ] Add Repository/DAO layer
- [ ] Implement Service layer
- [ ] Add comprehensive unit and integration tests
- [ ] Move database credentials to environment variables
- [ ] Add Bean Validation annotations
- [ ] Implement proper exception handling
- [ ] Add logging framework (SLF4J/Logback)
- [ ] Create REST API endpoints
- [ ] Add API documentation

## License

This project is for educational purposes.

## Author

Created as part of the Hibernate 9 development course.
