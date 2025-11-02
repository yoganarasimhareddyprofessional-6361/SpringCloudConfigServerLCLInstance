---

# 🌩️ Spring Cloud Config Server — Microservices Configuration Management

---

## 🧩 Concept Overview

In a **Microservices Architecture**, each microservice (`MS#`) usually has its own `application.properties` or `application.yml` file.

Many of these configuration key-value pairs (`key=value`) can be **duplicated** across services.

➡️ To avoid duplication and centralize configuration, we use **Spring Cloud Config Server**.

---

### ⚙️ Purpose

| Problem | Solution |
| --- | --- |
| Multiple microservices have duplicate configurations | Externalize shared configurations into a **Config Server** |
| Manual updates across microservices | Centralized config in a **Git repository** |
| Requires app restart for new configs | Use **@RefreshScope** and **Spring Actuator** for dynamic refresh |

---

## 🏗️ High-Level Architecture

```
             ┌─────────────────────────────┐
             │         GitHub Repo          │
             │   (application.properties)   │
             └─────────────┬───────────────┘
                           │
                           ▼
             ┌─────────────────────────────┐
             │     Spring Cloud Config      │
             │          Server              │
             │     Port: 8888               │
             └─────────────┬───────────────┘
                           │
      ┌────────────────────┼──────────────────────┐
      ▼                    ▼                      ▼
┌─────────────┐     ┌─────────────┐        ┌─────────────┐
│  Cart MS#   │     │  Order MS#  │        │  Payment MS# │
│ ConfigClient│     │ ConfigClient│        │ ConfigClient │
└─────────────┘     └─────────────┘        └─────────────┘

```

---

## ⚡ Key Features

- Centralized configuration management via Git
- Dynamic updates with `@RefreshScope`
- Works seamlessly with Spring Boot and Eureka
- Default Config Server port → **`8888`**
- Each microservice imports config via:

    ```
    spring.config.import=optional:configserver:http://localhost:8888
    
    ```


---

## 🚀 Implementation Steps

### **Stage 1: Create GitHub Repository**

1. Go to [GitHub Signup](https://github.com/signup)
2. Create a new repository

   **Example:** `SpringCloudConfigServer`

3. Add a file:

   **`application.properties`**

    ```
    my.yog = TEST YOG
    my.dis = TEST DIS
    
    ```

4. Commit changes

   **Git URL:**

   https://github.com/yoganarasimhareddyprofessional-6361/SpringCloudConfigServer.git


---

### **Stage 2: Create Config Server Application**

**Project Name:** `SpringCloudConfigServerEx`

**Dependency:** `Config Server`

**Main Class:**

```java
@EnableConfigServer
@SpringBootApplication
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}

```

**`application.properties`:**

```
server.port=8888

spring.cloud.config.server.git.uri=<repo url>
spring.cloud.config.server.git.username=<username>
spring.cloud.config.server.git.password=<password>
spring.cloud.config.server.git.default-label=<branch-label>

```

✅ Run the app → Test at:

http://localhost:8888/actuator/refresh

---

### **Stage 3: Integrate Config Client (MS# Applications)(Cart  Application reuse same project)**

1. **Add Config Client dependency**

    ```
    Spring Starter → Config Client
    
    ```

2. **Configure Server URL in MS# properties**

    ```
    spring.config.import=optional:configserver:http://localhost:8888
    
    ```

3. **Execution Order**
   1. Run **Config Server**
   2. Run **Eureka Server**
   3. Run **All MS# apps**
4. **Test Example:**

   http://localhost:8084/cart/info


---

## 🔁 Refresh Scope — Dynamic Config Updates

### 🧠 Problem

When config changes in GitHub, MS# apps don’t automatically reload new values.

### ✅ Solution

Enable **Spring Cloud Refresh Scope**.

---

### **Implementation Steps**

1. **Add Actuator dependency**

    ```
    Spring Starter → Actuator
    
    ```

2. **Expose refresh endpoint**

    ```
    management.endpoints.web.exposure.include=*
    
    ```

3. **Annotate with `@RefreshScope`**

    ```java
    @RestController
    @RefreshScope
    public class CartController { ... }
    
    ```

4. **Update process:**
   - Modify GitHub config
   - Run:

       ```
       POST http://localhost:8082/actuator/refresh
       
       ```

   - Verify changes via:

       ```
       GET http://localhost:8082/cart/info
       
       ```


---

## 🕒 Auto Refresh Using Scheduler

To automate refresh calls without Postman:

**Project Name:** `SpringCloudSchedulerService`

**Dependency:** Web + Scheduling

**`application.properties`:**

```
spring.application.name=SpringCloudSchedulerService
server.port=9601

spring.config.import=optional:configserver:http://localhost:8888

```

**Main Class:**

```java
@EnableScheduling
@SpringBootApplication
public class SchedulerApp {
    public static void main(String[] args) {
        SpringApplication.run(SchedulerApp.class, args);
    }
}

```

**Scheduler Code:**

```java
@Component
public class FetchLatestDataFromProps {

    @Scheduled(cron = "10 * * * * *")
    public void fetch() {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        HttpEntity<String> entity = new HttpEntity<>("{}", headers);

        RestTemplate rt = new RestTemplate();
        String output = rt.postForEntity(
            "http://localhost:8082/actuator/refresh",
            entity,
            String.class
        ).getBody();

        System.out.println(output);
    }
}

```

---

## 🧠 Notes

- `ConfigServerConfigDataLoader` (from Spring Cloud) automatically fetches config data from the Config Server.
- Config server properties override local properties when duplicates exist.
- Recommended order:

  **Eureka → Config Server → Microservices**


---

## ✅ Summary

| Component | Purpose |
| --- | --- |
| **GitHub Repo** | Stores configuration files |
| **Config Server (8888)** | Exposes configuration via REST |
| **Config Client (MS#)** | Fetches config dynamically |
| **Actuator + @RefreshScope** | Enables runtime refresh |
| **Scheduler Service** | Automates refresh calls |

---