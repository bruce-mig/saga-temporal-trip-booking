## Temporal Saga Trip Booking (Spring Boot + Temporal)

A Spring Boot application demonstrating Saga orchestration with the Temporal Java SDK. It models a simple trip booking flow (flight, hotel, transport) with compensation and a human confirmation step. Temporal runs locally via Docker, and you can observe executions in the Temporal Web UI.

- App port: `9191`
- Swagger UI: `http://localhost:9191/swagger-ui/index.html`
- Temporal UI: `http://localhost:8088`

### Why Temporal for Saga orchestration

- **Automatic retries**: Activities are retried based on policy without custom retry code. In this app, activities use a retry policy with up to 3 attempts.
- **Timeout handling**: Built-in timeouts for Activities and timers in Workflows (e.g., waiting for human confirmation with a 2-minute deadline).
- **Long-running workflows**: Workflows can run for minutes, hours, or days without losing progress; Temporal durably persists state and event history.
- **Failure recovery**: If your worker or process crashes, Temporal replays event history and resumes from the last persisted state.
- **State management**: Durable execution captures workflow state transitions and events, eliminating fragile ad-hoc state machines.

References:   
• [Temporal](https://temporal.io/)  
• [Get started with Temporal Java](https://learn.temporal.io/getting_started/java/)  

### Architecture (high-level)


### Execution flow (sequence)


### Project layout (key parts)

- `controller/TravelWorkflowController` — REST endpoints to start and confirm the booking workflow
- `workflow/TravelWorkflow`, `workflow/TravelWorkflowImpl` — Workflow interface/implementation with Saga compensation and confirmation wait
- `activities/TravelActivities`, `activities/TravelActivitiesImpl` — Activity contracts and demo implementations (currently logging; replace with real calls)
- `starter/TravelBookingWorkflowStarter` — Starts workflows and sends signals via Temporal client
- `config/TemporalConfig` — Configures Temporal worker and service stubs; registers workflows and activities on `TRAVEL_TASK_QUEUE`

### Prerequisites

- Docker and Docker Compose
- Java 21
- Maven 3.9+

### Run Temporal locally

This repository includes `docker-compose.yml` that starts Temporal (with Postgres) and the Temporal Web UI.

```bash
docker compose -f docker-compose.yml up -d
# Temporal Service: 127.0.0.1:7233 (exposed)
# Temporal UI: http://localhost:8088
```

Wait a few seconds for Temporal to become healthy before starting the app.

### Start the Spring Boot app

```bash
# from project root
mvn spring-boot:run
# or build and run
mvn -DskipTests package && java -jar target/saga-temporal-trip-booking-0.0.1-SNAPSHOT.jar
```

- Swagger UI: `http://localhost:9191/swagger-ui/index.html`
- Temporal UI: `http://localhost:8088/namespaces/default/workflows`

### API usage

- **Start booking workflow**
  - Method: `POST`
  - Path: `/api/v1/travel/book`
  - Body:
    ```json
    {
      "userId": "u123",
      "destination": "Zanzibar",
      "travelDate": "2025-08-20"
    }
    ```
  - Example:
    ```bash
    curl -X POST http://localhost:9191/api/v1/travel/book \
      -H 'Content-Type: application/json' \
      -d '{"userId":"u123","destination":"Zanzibar","travelDate":"2025-08-20"}'
    ```

- **Confirm booking (send signal)**
  - Method: `POST`
  - Path: `/api/v1/travel/confirm/{userId}`
  <!-- - Important: The current controller expects `userId` as a query parameter. Until updated to `@PathVariable`, call with both path and query param: -->
    ```bash
    curl -X POST "http://localhost:9191/api/v1/travel/confirm/u123?userId=u123"
    ```

Notes:
- A workflow is started with id `travel_{userId}` on task queue `TRAVEL_TASK_QUEUE`.
- The workflow waits up to 2 minutes for a confirmation signal (`sendConfirmationSignal`). On timeout, it automatically cancels the booking (demonstrating compensation).

### Observe in Temporal UI

Open `http://localhost:8088/namespaces/default/workflows` and search for Workflow ID `travel_u123`. Inspect the event history to see activity retries, timers, signals, and any compensation.

### How it works (internals)

- `TravelWorkflowImpl#bookTrip` creates an Activity stub with:
  - Retry policy: maxAttempts = 3
  - Start-to-close timeout: 10 seconds
- A `Saga` is used to register compensations for each successful step.
- The workflow calls `Workflow.await(Duration.ofMinutes(2), condition)` to wait for human confirmation.
<!-- - `TravelActivitiesImpl` currently logs operations; replace with real HTTP/gRPC/Kafka integrations as you evolve the system. -->

<!-- ### Development

```bash
# run unit tests
mvn test

# format/lint (add your preferred tools/plugins) -->
```

<!-- Common tips:
- Ensure Docker has exposed port `7233` and the app can reach Temporal at `127.0.0.1:7233`.
- If you change the task queue, update it in both the worker (`TemporalConfig`) and the starter (`TravelBookingWorkflowStarter`).
- To re-run a failed workflow with the same ID, terminate or use a new `userId` (IDs must be unique unless configured otherwise). -->

<!-- ### Roadmap / TODOs -->

<!-- - **Replace logging with real services**:
  - Flight: REST/HTTP client with retries/timeouts
  - Hotel: gRPC integration
  - Transport: Kafka producer/consumer
- **Idempotency and deduplication** in Activities
- **Add tests** using `temporal-testing` for Workflow and Activity logic
- **Observability**: Integrate metrics/tracing (Micrometer, OpenTelemetry)
- **Configuration**: Externalize timeouts/retry policies via `application.yaml`
- **Error handling**: Fine-tune retry strategies per Activity
- **Security**: Add authentication/authorization to REST endpoints
- **Dockerize the app** and compose alongside Temporal -->

### Contributing

Contributions are welcome!

1. Fork the repo and create a feature branch.
2. Write clear, small edits with tests where possible.
3. Run `mvn test` and ensure the app starts locally.
4. Open a PR describing the change, motivation, and testing notes.

Guidelines:
- Follow meaningful naming and clear code structure.
- Prefer explicit types and early returns; avoid deep nesting.
- Keep public APIs documented via Swagger annotations where helpful.

### Cleanup

```bash
# stop app (Ctrl+C if running in foreground)

# stop Temporal stack
docker compose -f docker-compose.yml down -v
```

<!-- ### License

Add a license file for your preferred OSS license (e.g., MIT). If omitted, all rights reserved by default. -->

