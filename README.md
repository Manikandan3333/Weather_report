# Weather API - Spring Boot Project

A simple Spring Boot application that processes weather data from a CSV file and serves it via REST APIs.

## Prerequisites

- **Java 17** or higher
- **Maven** (included via Maven Wrapper `mvnw`)

## Setup & Running

1. **Prepare Data**: Ensure `weather.csv` is present in the project root directory.
2. **Database**: The application uses an in-memory H2 database. It will automatically create the schema and load data from `weather.csv` on startup.
3. **Run the Application**:
   Open a terminal in the project root and run:
   ```powershell
   # On Windows
   ./mvnw.cmd spring-boot:run
   ```
   The server will start on port `8081`.

## API Endpoints

Once the application is running, you can access the following endpoints:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/weather/all` | Retrieves all weather records. |
| `GET` | `/weather/filter?cond={Condition}` | Filters records by weather condition (e.g., `Rain`, `Smoke`). |
| `GET` | `/weather/sort` | Retrieves all records sorted by temperature (ascending). |

### Example Usage (PowerShell)

```powershell
# Get all records
Invoke-RestMethod -Uri http://localhost:8081/weather/all

# Filter by Rain
Invoke-RestMethod -Uri "http://localhost:8081/weather/filter?cond=Rain"

# Get sorted records
Invoke-RestMethod -Uri http://localhost:8081/weather/sort
```

## Configuration

Port and database settings can be found in `src/main/resources/application.properties`:
- Port: `8081`
- H2 Console: Available at `/h2-console` if enabled (currently in-memory only).
