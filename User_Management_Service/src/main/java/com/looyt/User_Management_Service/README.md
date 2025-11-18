# User Management Service

Java & Spring Boot ilə yazılmış mikroservis. İstifadəçilərin yaradılması, yenilənməsi, silinməsi və axtarışı üçün REST API təqdim edir. Proyekt Docker və Docker Compose ilə konteynerləşdirilib.

---

##  Texnologiyalar
- Java 17
- Spring Boot 3
- Spring Web (REST API)
- Spring Data JPA (Hibernate)
- Bean Validation (Jakarta Validation)
- PostgreSQL
- Docker & Docker Compose
- Lombok

---

##  Layihə strukturu

```
src/main/java/com/looyt/User_Management_Service
 ├── controller      # REST endpoint-lər
 ├── service         # Biznes məntiqi
 ├── repository      # JPA repository-lər
 ├── dto             # Request/Response modelləri
 ├── exception       # Custom exception-lər və GlobalExceptionHandler
 └── entity          # JPA entity-lər
```

---

##  Başlatma

### ✔️ Docker ilə (tövsiyə olunur)

```bash
docker compose build
docker compose up -d
```

Servis işləyəcək:
- http://localhost:8080

Loglara baxmaq:

```bash
docker compose logs -f user-management-service
```

---

### ✔️ Lokal Run (IDE ilə)

1. `application.yml` daxilində DB konfiqurasiyasını düzəlt
2. `mvn clean install`
3. `UserManagementServiceApplication` run et

---

##  ENV dəyişənləri (docker və production üçün)

```env
DB_HOST=postgres
DB_PORT=5432
DB_NAME=user_db
DB_USERNAME=user
DB_PASSWORD=secret
SPRING_PROFILES_ACTIVE=prod
```

---

##  API Endpoint-lər

### İstifadəçi yarat
**POST /api/v1/users**

Body:
```json
{
  "firstName": "Servan",
  "lastName": "Memizade",
  "email": "memizadeservan8@gmail.com",
}
```

### İstifadəçi siyahısı
**GET /api/v1/users**

### İstifadəçi tap (ID ilə)
**GET /api/v1/users/{id}**

404 halında: `ResourceNotFoundException`

---

## Exception Handling

- `ResourceNotFoundException` → **404**
- `MethodArgumentNotValidException` → **400**
    - `{"field": "message"}` formatında qaytarılır

---

##  Test

```bash
mvn test
```

---

##  Gələcək inkişaflar

- Roles & Permissions
- Audit logging
- Swagger UI
- Daha geniş filterləmə

---

##  Müəllif
Ad:Servan
GitHub:Servan872
