# 🔐 Spring Security Implementation Guide


This guide will help you understand how to implement **Spring Security** in a Spring Boot project using **simple English**. It includes full project requirements, setup, and explanations.

---

## 📋 Project Requirements

### ✅ Features to Implement
1. User registration with encoded (encrypted) password.
2. Login authentication using email/username and password.
3. Role-based access control (ADMIN / USER).
4. Protected endpoints.
5. JWT-based authentication (optional but recommended).
6. Logout functionality.
7. Basic UI using Postman / simple frontend (optional).

### ⚙️ Technologies Used
- Java 17+
- Spring Boot 3.x
- Spring Security
- Spring Data JPA
- MySQL / H2
- Lombok (for less boilerplate code)
- JWT (optional but important)

---

## 📁 Project Structure
```
com.example.securitydemo
├── controller
├── dto
├── entity
├── repository
├── security
├── service
└── SecurityDemoApplication.java
```

---

## 🧱 Step-by-Step Implementation

### 1. ✅ Add Dependencies in `pom.xml`
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

---

### 2. 👤 Create User Entity
```java
@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;
    private String email;
    private String password;

    @ElementCollection(fetch = FetchType.EAGER)
    private Set<String> roles;

    private boolean enabled;
}
```

---

### 3. 🗃️ Create Repository
```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
```

---

### 4. 🔐 Configure Security
```java
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final UserDetailsServiceImpl userDetailsService;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.csrf().disable()
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin()
            .and()
            .logout();
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationManager authManager(HttpSecurity http) throws Exception {
        return http.getSharedObject(AuthenticationManagerBuilder.class)
                   .userDetailsService(userDetailsService)
                   .passwordEncoder(passwordEncoder())
                   .and()
                   .build();
    }
}
```

---

### 5. 🧠 Create UserDetailsService Implementation
```java
@Service
@RequiredArgsConstructor
public class UserDetailsServiceImpl implements UserDetailsService {

    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        User user = userRepository.findByEmail(email)
                     .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        return new org.springframework.security.core.userdetails.User(
            user.getEmail(),
            user.getPassword(),
            user.getRoles().stream()
                .map(SimpleGrantedAuthority::new)
                .collect(Collectors.toList())
        );
    }
}
```

---

### 6. 📮 Authentication Controller
```java
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final UserService userService;

    @PostMapping("/register")
    public ResponseEntity<String> register(@RequestBody RegisterRequest request) {
        userService.register(request);
        return ResponseEntity.ok("User registered successfully");
    }
}
```

---

### 7. 🎯 Register DTO
```java
@Data
public class RegisterRequest {
    private String username;
    private String email;
    private String password;
}
```

---

### 8. ⚙️ Service to Handle Registration
```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public void register(RegisterRequest request) {
        User user = User.builder()
                .username(request.getUsername())
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword()))
                .roles(Set.of("USER"))
                .enabled(true)
                .build();
        userRepository.save(user);
    }
}
```

---

## ✅ Test API
- Use Postman to test the `/api/auth/register` endpoint.
- Try accessing any other endpoint — it should be protected by Spring Security.

---

## 🔑 Optional: JWT Integration
You can later upgrade to JWT by adding filters and generating tokens upon login.

---

## ✅ Summary
You now have a basic Spring Boot project with Spring Security:
- User registration
- Encrypted password storage
- Role-based access
- Authentication + authorization setup

Let me know if you want the JWT version or login implementation too!


