# Spring Boot Todo Application 📝

A full-featured task management web application built with **Spring Boot**, featuring a beautiful responsive UI and powerful backend functionality.

## ✨ Features

- ✅ **Create, Read, Update, Delete (CRUD)** - Full todo management
- ✅ **Task Completion Tracking** - Mark todos as completed/incomplete
- ✅ **Status Filtering** - View all, active, or completed todos
- ✅ **Responsive Design** - Works on desktop and mobile devices
- ✅ **Beautiful UI** - Modern gradient design with smooth animations
- ✅ **In-Memory Database** - H2 database for quick setup
- ✅ **Spring Data JPA** - Efficient data persistence
- ✅ **Thymeleaf Templates** - Server-side template rendering

## 🛠 Tech Stack

| Technology | Purpose |
|-----------|----------|
| **Java 17+** | Programming language |
| **Spring Boot 3.1** | Web framework |
| **Spring Data JPA** | Database access layer |
| **Thymeleaf** | Template engine |
| **H2 Database** | In-memory database |
| **Maven** | Build tool |
| **Lombok** | Code generator |

## 📋 Project Structure

```
spring-boot-todo-app/
├── pom.xml                              # Maven configuration
├── README.md                            # This file
└── src/
    └── main/
        ├── java/com/example/todoapp/
        │   ├── TodoApplication.java     # Main application class
        │   ├── controller/
        │   │   └── TodoController.java  # Request handlers
        │   ├── model/
        │   │   └── Todo.java            # Entity model
        │   ├── repository/
        │   │   └── TodoRepository.java  # Data access layer
        │   └── service/
        │       └── TodoService.java     # Business logic
        └── resources/
            ├── application.properties   # Configuration
            └── templates/
                ├── index.html           # Main page
                ├── create.html          # Create todo form
                └── edit.html            # Edit todo form
```

## 🚀 Getting Started

### Prerequisites

- **Java 17+**
- **Maven 3.6+**
- Any modern web browser

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/steveWafo/spring-boot-todo-app.git
   cd spring-boot-todo-app
   ```

2. **Build the project**
   ```bash
   mvn clean install
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. **Access the application**
   - Open your browser and navigate to: `http://localhost:8080/todos`

### Running Tests

```bash
mvn test
```

## 📖 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/todos` | View all todos |
| `GET` | `/todos/create` | Show create form |
| `POST` | `/todos/create` | Create new todo |
| `GET` | `/todos/edit/{id}` | Show edit form |
| `POST` | `/todos/edit/{id}` | Update todo |
| `GET` | `/todos/toggle/{id}` | Toggle completion status |
| `GET` | `/todos/delete/{id}` | Delete todo |

## 🎨 User Interface

The application features a modern, responsive interface with:

- **Gradient Background** - Beautiful purple gradient theme
- **Tab Navigation** - Switch between All, Active, and Completed todos
- **Status Indicators** - Visual indication of todo completion
- **Action Buttons** - Easy-to-use action buttons for each todo
- **Responsive Layout** - Optimized for all screen sizes

### Tabs:
- **All** - View all todos
- **Active** - View only incomplete todos
- **Completed** - View only completed todos

## 🗄 Database

The application uses **H2 in-memory database** with:

- Automatic table creation via Hibernate
- Timestamps for creation and updates
- Easy migration to MySQL or PostgreSQL

### Access H2 Console:
```
URL: http://localhost:8080/h2-console
Username: sa
Password: (leave empty)
JDBC URL: jdbc:h2:mem:testdb
```

## 🔧 Configuration

Edit `src/main/resources/application.properties` to customize:

```properties
# Server port
server.port=8080

# Database settings
spring.datasource.url=jdbc:h2:mem:testdb

# JPA/Hibernate
spring.jpa.hibernate.ddl-auto=update
```

## 🚀 Deployment

### Build as JAR

```bash
mvn clean package
java -jar target/spring-boot-todo-app-1.0.0.jar
```

### Using Docker

Create a `Dockerfile`:
```dockerfile
FROM openjdk:17-slim
COPY target/spring-boot-todo-app-1.0.0.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

Build and run:
```bash
docker build -t spring-boot-todo-app .
docker run -p 8080:8080 spring-boot-todo-app
```

## 📝 Usage Example

1. **Create a Todo**
   - Click "Create New Todo" button
   - Enter title and optional description
   - Click "Create Todo"

2. **View Todos**
   - Switch between tabs to filter todos
   - All todos are displayed with their status

3. **Edit a Todo**
   - Click "Edit" button on any todo
   - Modify title, description, or completion status
   - Click "Update Todo"

4. **Complete a Todo**
   - Click "✓ Done" button to mark as complete
   - Click "↩ Undo" to mark as incomplete

5. **Delete a Todo**
   - Click "Delete" button
   - Confirm deletion

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📜 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Steve Wafo** - Full-stack Java Developer

- GitHub: [@steveWafo](https://github.com/steveWafo)
- Profile: [steveWafo's GitHub Profile](https://github.com/steveWafo)

## 🙏 Acknowledgments

- Spring Boot Community
- Thymeleaf Team
- H2 Database

## 📞 Support

For issues, questions, or suggestions, please open a GitHub issue or contact the maintainer.

---

**Happy coding! 🎉**