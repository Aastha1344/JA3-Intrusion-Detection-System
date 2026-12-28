# JA3 Intrusion Detection System

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge\&logo=openjdk\&logoColor=white)" alt="Java 17"/>
&#x20; \<img src="[https://img.shields.io/badge/Spring%20Boot-3.5.6-6DB33F?style=for-the-badge&logo=springboot&logoColor=white](https://img.shields.io/badge/Spring%20Boot-3.5.6-6DB33F?style=for-the-badge\&logo=springboot\&logoColor=white)" alt="Spring Boot"/>
&#x20; \<img src="[https://img.shields.io/badge/MariaDB-Database-003545?style=for-the-badge&logo=mariadb&logoColor=white](https://img.shields.io/badge/MariaDB-Database-003545?style=for-the-badge\&logo=mariadb\&logoColor=white)" alt="MariaDB"/>
&#x20; \<img src="[https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" alt="JavaScript"/>
&#x20; \<img src="[https://img.shields.io/badge/Chart.js-Visualization-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white](https://img.shields.io/badge/Chart.js-Visualization-FF6384?style=for-the-badge\&logo=chartdotjs\&logoColor=white)" alt="Chart.js"/>
&#x20; \<img src="[https://img.shields.io/badge/Maven-Build%20Tool-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white](https://img.shields.io/badge/Maven-Build%20Tool-C71A36?style=for-the-badge\&logo=apachemaven\&logoColor=white)" alt="Maven"/>
\</p>

\<p align="center">
&#x20; A JA3 TLS fingerprint-based intrusion detection prototype featuring database-backed fingerprint identification, heuristic threat assessment, and a browser-based monitoring dashboard.
\</p>

---

## Overview

The **JA3 Intrusion Detection System (JA3 IDS)** is a collaborative project that explores the use of TLS client fingerprinting to identify potentially suspicious network activity.

JA3 fingerprinting represents characteristics of a TLS client handshake as a fingerprint hash. This project processes submitted JA3 hashes, checks them against stored fingerprint records, and applies a frequency-based heuristic to generate threat assessments.

Built using Java and Spring Boot, the application combines REST API development, relational database persistence, scheduled traffic simulation, and a browser-based monitoring dashboard.

## Key Features

- **JA3 Fingerprint Processing:** Accepts JA3 hashes through REST API endpoints.
- **Database-Backed Identification:** Uses MariaDB and Spring Data JPA to retrieve stored fingerprint records.
- **Heuristic Threat Assessment:** Combines known malicious fingerprint records with repeated-hit frequency to calculate threat levels.
- **Automated Traffic Simulation:** Generates sample fingerprint requests at scheduled intervals.
- **Monitoring Dashboard:** Displays the latest fingerprint, hit count, threat level, status, and detection message.
- **Event Monitoring:** Maintains a recent in-memory event feed.
- **Interactive Data Visualisation:** Uses Chart.js to display threat-level and hit-frequency trends.
- **Layered Backend Architecture:** Separates controllers, services, repositories, entities, and data-transfer objects.

## System Architecture

The application follows a layered architecture in which the dashboard and traffic simulator communicate with the Spring Boot REST API. The backend service coordinates fingerprint lookup, heuristic assessment, and event updates.

```mermaid
flowchart TD
    A["Traffic Simulator"] --> B["JA3 REST Controller"]
    C["Dashboard / API Request"] --> B
    B --> D["JA3 Fingerprint Service"]
    D --> E["Frequency-Based Heuristic"]
    D --> F["JA3 Fingerprint Repository"]
    F --> G[("MariaDB Database")]
    E --> H["Detection Response"]
    G --> H
    H --> I["Latest Result & Event Buffer"]
    I --> J["Monitoring Dashboard"]
    J --> K["Charts & Traffic Feed"]
```

### Detection Workflow

1. A JA3 hash is submitted through the processing endpoint.
2. The backend increments the in-memory frequency counter for that hash.
3. The service queries MariaDB for the corresponding fingerprint record.
4. The stored malicious flag and hit frequency are used to calculate the threat level.
5. The service generates a response containing the hash, hit count, threat level, status, message, and timestamp.
6. The latest result and event history are updated.
7. The dashboard periodically retrieves the latest result and event history to refresh its monitoring components.

## Threat Assessment Logic

The current implementation uses a rule-based heuristic combining database lookup and repeated-hit frequency.

| Condition                                    | Threat Level | Status  |
| -------------------------------------------- | -----------: | ------- |
| Fingerprint marked malicious in the database |            7 | WARNING |
| Fingerprint not marked malicious             |          1–3 | OK      |

The implemented scoring logic is:

```java
int threatLevel = malicious ? 7 : Math.min(hits, 3);
```

Where:

- `malicious` indicates whether the fingerprint record is marked as malicious in the database.
- `hits` represents the number of times the same hash has been processed during the current application runtime.
- A known malicious fingerprint receives a threat level of 7.
- Other fingerprints receive a frequency-based score capped at 3.

**Note:** This is a demonstration heuristic, not a calibrated security scoring model. An unlisted malicious fingerprint is not automatically identified as malicious by this implementation.

## Technology Stack

| Category              | Technologies               |
| --------------------- | -------------------------- |
| Programming Language  | Java 17                    |
| Backend Framework     | Spring Boot 3.5.6          |
| API Development       | Spring Web, REST APIs      |
| Persistence           | Spring Data JPA, Hibernate |
| Database              | MariaDB                    |
| Frontend              | HTML5, CSS3, JavaScript    |
| Data Visualisation    | Chart.js                   |
| Build Tool            | Apache Maven               |
| Database Connectivity | MariaDB JDBC Driver        |

## Project Structure

```text
JA3-Intrusion-Detection-System/
│
├── README.md
├── .gitignore
│
└── ja3ids/
    ├── pom.xml
    ├── mvnw
    ├── mvnw.cmd
    │
    └── src/
        └── main/
            ├── java/
            │   └── com/IDS/ja3ids/
            │       ├── DTO/
            │       │   ├── MIDecisionResponse.java
            │       │   └── MIRequest.java
            │       │
            │       ├── controller/
            │       │   ├── HomeController.java
            │       │   └── JA3FingerprintController.java
            │       │
            │       ├── entity/
            │       │   └── JA3Fingerprint.java
            │       │
            │       ├── repository/
            │       │   └── JA3FingerprintRepository.java
            │       │
            │       ├── services/
            │       │   ├── JA3FingerprintServices.java
            │       │   ├── MLClientService.java
            │       │   └── TrafficSimulatorService.java
            │       │
            │       └── Ja3idsApplication.java
            │
            └── resources/
                ├── application-example.properties
                └── static/
                    ├── index.html
                    ├── css/
                    │   └── dashboard.css
                    ├── js/
                    │   ├── api.js
                    │   ├── charts.js
                    │   └── dashboard.js
                    └── libs/
                        └── chart.min.js
```

**Frontend implementation note:** The active dashboard logic and Chart.js initialisation are currently embedded in `index.html`. The separate `api.js`, `dashboard.js`, and `charts.js` files are not currently wired into the dashboard.

## REST API Documentation

The application exposes the following REST endpoints:

### 1. Process a JA3 Fingerprint

| Property | Details                                                    |
| -------- | ---------------------------------------------------------- |
| Method   | GET                                                        |
| Endpoint | `/api/ja3/process/{ja3Hash}`                               |
| Purpose  | Processes a fingerprint and generates a threat assessment. |

Example:

```http
GET http://localhost:8080/api/ja3/process/72a589da586844d7f0818ce684948eea
```

### 2. Retrieve the Latest Detection Result

| Property | Details                                            |
| -------- | -------------------------------------------------- |
| Method   | GET                                                |
| Endpoint | `/api/ja3/latest`                                  |
| Purpose  | Retrieves the latest processed fingerprint result. |

Example:

```http
GET http://localhost:8080/api/ja3/latest
```

### 3. Retrieve Detection Event History

| Property | Details                                                       |
| -------- | ------------------------------------------------------------- |
| Method   | GET                                                           |
| Endpoint | `/api/ja3/logs`                                               |
| Purpose  | Retrieves the recent event history maintained by the backend. |

Example:

```http
GET http://localhost:8080/api/ja3/logs
```

### Sample API Response

```json
{
  "hits": 1,
  "ja3Hash": "72a589da586844d7f0818ce684948eea",
  "malicious": false,
  "message": "Traffic normal",
  "threatLevel": 1,
  "status": "OK",
  "timestamp": "2026-12-28T12:00:00Z"
}
```

*The timestamp above is illustrative.*

## Database Design

The application uses a MariaDB database to maintain JA3 fingerprint records.

### Table: `ja3_fingerprints`

| Column           | Description                                           |
| ---------------- | ----------------------------------------------------- |
| `id`             | Unique record identifier                              |
| `ja3_hash`       | Stored JA3 fingerprint hash                           |
| `malicious_flag` | Indicates whether the fingerprint is marked malicious |
| `threat_level`   | Stored threat-level field                             |
| `created_at`     | Record creation timestamp                             |

The `JA3Fingerprint` entity maps this table through Jakarta Persistence annotations, while `JA3FingerprintRepository` provides database access through Spring Data JPA.

The current detection service uses the stored malicious flag for its assessment. The stored threat-level field is not currently used in the scoring calculation.

## Getting Started

### Prerequisites

Make sure the following are installed:

- Java Development Kit (JDK) 17
- MariaDB Server
- Git
- An IDE such as IntelliJ IDEA or VS Code

The project includes Maven Wrapper scripts, so a separate Maven installation is not required.

### 1. Clone the Repository

```bash
git clone https://github.com/Aastha1344/JA3-Intrusion-Detection-System.git
```

Navigate to the backend directory:

```bash
cd JA3-Intrusion-Detection-System/ja3ids
```

### 2. Create the Database

Open your MariaDB client and execute:

```sql
CREATE DATABASE ids_db;
```

### 3. Configure Database Connectivity

Create a local file named:

`src/main/resources/application.properties`

Use the following configuration and replace the placeholders with your own local database credentials:

```properties
spring.application.name=ja3ids

# MariaDB Database Configuration
spring.datasource.url=jdbc:mariadb://localhost:3306/ids_db
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver

# Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MariaDBDialect

# Server Configuration
server.port=8080
```

**Security:** Keep this local configuration file out of version control. Never commit actual database credentials.

### 4. Run the Application

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux or macOS:

```bash
./mvnw spring-boot:run
```

Once the application starts, open the dashboard at:

```text
http://localhost:8080/index.html
```

The backend status endpoint is available separately at:

```text
http://localhost:8080/
```

## Dashboard Components

The monitoring interface includes:

| Component                  | Function                                                                  |
| -------------------------- | ------------------------------------------------------------------------- |
| Latest Fingerprint Card    | Displays the most recently processed JA3 hash                             |
| Hit Counter                | Displays the number of occurrences of the hash during the current runtime |
| Threat Level               | Displays the calculated threat score                                      |
| Status Indicator           | Displays the current assessment status                                    |
| Traffic Feed               | Displays recent detection events                                          |
| Threat Level Chart         | Visualises threat-level changes                                           |
| Hits vs Threat Level Chart | Compares fingerprint hit frequency and threat level                       |

The traffic simulator triggers processing requests every five seconds, while the dashboard periodically refreshes its displayed data.

## Current Scope and Limitations

The current implementation is a prototype intended to demonstrate fingerprint-based identification and monitoring.

- Traffic generation is performed through a scheduled simulator using predefined sample hashes.
- The application accepts JA3 hashes as inputs; it does not itself capture network packets or extract JA3 fingerprints from live TLS handshakes.
- Detection currently relies on stored fingerprint flags and a simple frequency-based heuristic.
- The event buffer and frequency counters are maintained in application memory and reset when the application restarts.
- The ML client class is present as an integration scaffold, but model inference is not connected to the active detection workflow.
- The current configuration and permissive CORS settings should be hardened before production deployment.

## Contributors

This project was collaboratively developed by:

- **Aastha Mishra** — [GitHub Profile](https://github.com/Aastha1344)
- **Shreya Gandroli** — [GitHub Profile](https://github.com/Code-Alchemist2005)

---

\<p align="center">   \<strong>JA3 Intrusion Detection System\</strong>\<br/>   Exploring TLS fingerprint-based threat identification and security monitoring. \</p>
