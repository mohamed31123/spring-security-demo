# 🔐 SpringSecurityDemo

A beginner-friendly Spring Boot project demonstrating how to configure **Spring Security** with in-memory users, role-based access control, and Thymeleaf views. Built as a learning exercise following the MLIAEdu platform tutorial.

---

## 📁 Project Structure

```
SpringSecurityDemo/
├── src/
│   └── main/
│       ├── java/ma/fstg/security/
│       │   ├── config/
│       │   │   └── SecurityConfig.java       # Security configuration (users + routes)
│       │   ├── web/
│       │   │   └── HomeController.java       # HTTP controllers
│       │   └── SpringSecurityDemoApplication.java
│       └── resources/
│           ├── templates/
│           │   ├── admin-dashboard.html      # Admin-only page
│           │   └── user-dashboard.html       # User page
│           ├── static/
│           └── application.properties
├── pom.xml
└── README.md
```

---

## ⚙️ Configuration (`application.properties`)

```properties
spring.application.name=SpringSecurityDemo
server.port=7070

spring.datasource.url=jdbc:mysql://localhost:3306/security_test?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

springdoc.api-docs.path=/api-docs
springdoc.swagger-ui.path=/swagger-ui.html
```

---

## 🔒 Security Configuration

The `SecurityConfig.java` class (in `ma.fstg.security.config`) defines two in-memory users and protects routes by role.

```java
@Configuration
public class SecurityConfig {

    @Bean
    public UserDetailsService userDetailsService() {
        UserDetails admin = User.withUsername("admin")
                .password("{noop}1234")   // {noop} = no encoding (learning only)
                .roles("ADMIN")
                .build();

        UserDetails user = User.withUsername("user")
                .password("{noop}1111")
                .roles("USER")
                .build();

        return new InMemoryUserDetailsManager(admin, user);
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin()
            .and()
            .logout();

        return http.build();
    }
}
```

### 🧑‍💻 In-Memory Users

| Username | Password | Role  | Can access         |
|----------|----------|-------|--------------------|
| `admin`  | `1234`   | ADMIN | `/admin/**`, `/user/**` |
| `user`   | `1111`   | USER  | `/user/**` only    |

---

## 🛣️ Route Access Rules

| Route        | Who can access         |
|-------------|------------------------|
| `/admin/**` | `ADMIN` role only      |
| `/user/**`  | `USER` or `ADMIN` role |
| Any other   | Any authenticated user |

---

## 🚀 Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- MySQL running locally on port `3306`

### Run the application

```bash
# Clone the repo
git clone https://github.com/your-username/SpringSecurityDemo.git
cd SpringSecurityDemo

# Run with Maven
./mvnw spring-boot:run
```

Then open your browser at: [http://localhost:7070](http://localhost:7070)

You will be redirected to Spring Security's built-in login form. Use one of the credentials above.

---

## 📚 Key Concepts Explained

| Concept | Description |
|---|---|
| `@Configuration` | Marks the class as a source of Spring bean definitions |
| `UserDetailsService` | Interface used to declare users and their roles |
| `{noop}` prefix | Tells Spring not to encode the password — **for learning only, never use in production** |
| `SecurityFilterChain` | Defines HTTP security rules (which routes require which roles) |
| `formLogin()` | Enables Spring's built-in login page |
| `logout()` | Enables the `/logout` endpoint |
| `hasRole("ADMIN")` | Restricts a route to users with the ADMIN role |
| `hasAnyRole(...)` | Restricts a route to users with any of the listed roles |

---

## ⚠️ Important Notes

- The `{noop}` password encoder is **only for learning purposes**. In a real application, always use `BCryptPasswordEncoder`.
- In-memory users are lost when the application restarts. For production, load users from a database using `UserDetailsService` + JPA.

---

## 🔮 Next Steps to Explore

- [ ] Replace in-memory users with database users (MySQL + JPA)
- [ ] Use `BCryptPasswordEncoder` for password hashing
- [ ] Add JWT-based stateless authentication
- [ ] Implement method-level security with `@PreAuthorize`
- [ ] Add a custom login page instead of Spring's default

---

## 🛠️ Built With

- [Spring Boot 3.x](https://spring.io/projects/spring-boot)
- [Spring Security](https://spring.io/projects/spring-security)
- [Thymeleaf](https://www.thymeleaf.org/)
- [MySQL](https://www.mysql.com/)
- [SpringDoc OpenAPI (Swagger)](https://springdoc.org/)
- [Lombok](https://projectlombok.org/)

---

## 📝 License

This project is for educational purposes. Feel free to use or modify it for learning.

---
## Author : EDDINARI MOHAMED
