# spring-debugger

A small Spring Boot playground used as a **demo project for testing IntelliJ IDEA Ultimate**.

It is not meant to be a useful application. Every part of it exists to exercise a feature of
IDEA Ultimate — the Spring plugin, the debugger, database tooling, Docker/Testcontainers
integration and the AI assistant — on code that is deliberately a bit messy.

## What it's used to demo

| Area | What to try in IDEA Ultimate |
| --- | --- |
| Spring support | Beans diagram, endpoint gutter icons, `@Value`/property navigation, the Spring & Endpoints tool windows |
| Bean resolution | 14 `DisplayNameResolver` implementations in `service/displayname` — `@Primary`/`@Qualifier` puzzles and "which bean is actually injected?" |
| Debugger | `TransactionLevel1Service` … `TransactionLevel7Service` build a deep call chain for stepping, frame inspection, conditional breakpoints and logpoints |
| Property precedence | Profiles `dev`/`prod`/`test`/`jos` plus `FirstDayPrankProcessor`, an `EnvironmentPostProcessor` registered in `META-INF/spring.factories` that overrides `developer.name` with `<<UNDEFINED>>` |
| Legacy config | `legacy-context.xml` for XML bean support |
| Database tools | MySQL via `compose.yaml`, with `schema.sql` / `data.sql` |
| Testing | Testcontainers setup in `TestcontainersConfiguration` / `TestSpringDebuggerApplication` |
| AI assistant | `HomeController` contains intentional `todo:` markers and misleading comments to fix |

## Stack

- Java 21, Spring Boot 3.4.4 (Maven)
- Spring Web, Data JPA, Thymeleaf
- MySQL, started automatically through Spring Boot's Docker Compose support
- Testcontainers (MySQL) for tests

## Running it

Docker must be running — `spring-boot-docker-compose` starts the MySQL container from
`compose.yaml` on boot.

```bash
./mvnw spring-boot:run
```

Then open <http://localhost:8080>. The page shows the resolved display name and the customer
list; the button posts to `/add-random-customer`, which walks the seven-level transaction
chain — a good place to put the first breakpoint.

Pick a different profile to change `developer.name`:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=prod
```

Run the tests (Testcontainers, no Compose needed):

```bash
./mvnw test
```

## Notes

- Spring Boot Actuator is **not** on the classpath yet. `application-jos.properties` already sets
  `management.endpoint.health.show-details=always`, so add
  `spring-boot-starter-actuator` to `pom.xml` to demo the Actuator tab in the Run window.
- `HomeController` has lines marked `REMOVE THIS LINE BEFORE DEMO` — they are the "solution"
  for the live-coding steps and should be deleted before presenting.

## References

- Walkthrough video: <https://youtu.be/N_b72RO2tG4?si=jud9RteXhpQaawfo>
- Upstream project: <https://github.com/marcobehler/spring-debugger>
- Onboarding issue: <https://youtrack.jetbrains.com/issue/EVAN-15716/Marco-Onboarding-GenAI>
- IDEA Spring tutorial (Actuator section):
  <https://www.jetbrains.com/help/idea/2025.2/spring-support-tutorial.html?procedures.debugging&keymap=macOS#actuator>
