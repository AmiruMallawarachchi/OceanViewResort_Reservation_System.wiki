## Setup and Deployment

### Prerequisites

- **Java**: JDK 11 or later
- **Maven**: 3.6+ installed and on `PATH`
- **Database**: MySQL instance accessible from the application server
- **Application server**: Apache Tomcat 9+ or another Java EE–compatible servlet container

### Local setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/AmiruMallawarachchi/OceanViewResort_Reservation_System.git
   cd OceanViewResort_Reservation_System
   ```

2. **Configure database**

   - Edit `src/main/resources/db.properties`:
     - JDBC URL (host, port, database)
     - Username and password
     - HikariCP pool settings (if needed)
   - Ensure the target database exists and that any schema/migration scripts have been executed.

3. **Build the WAR**

   ```bash
   mvn clean package
   ```

   The final WAR will be generated as:

   - `target/OceanViewResort_Reservation_System.war`

### Deployment to Tomcat

1. **Copy the WAR**

   - Copy `target/OceanViewResort_Reservation_System.war` to Tomcat’s `webapps/` directory.

2. **Start Tomcat**

   - Start or restart the Tomcat server.
   - Watch the logs for database connection errors or missing configuration.

3. **Access the application**

   - By default:

     ```text
     http://localhost:8080/OceanViewResort_Reservation_System
     ```

4. **Environment-specific configuration**

   - For non-local environments (dev/stage/prod), externalize:
     - `db.properties`
     - Logging configuration
     - Email and Kafka settings
   - Use container‑specific mechanisms or environment variables as appropriate.

### Common troubleshooting tips

- **Database connection failures**
  - Verify JDBC URL, user, and password in `db.properties`.
  - Confirm MySQL is running and reachable from the server.

- **Build failures**
  - Run `mvn -X clean package` for verbose logs.
  - Check that all tests pass and JaCoCo coverage rules are satisfied.

- **Encoding issues**
  - The project uses UTF‑8; ensure Tomcat and your database are configured for UTF‑8 where appropriate.

