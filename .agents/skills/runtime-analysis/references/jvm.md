# JVM services (Spring Boot / Quarkus / Micronaut)

Intent: derive the launch contract from build files and annotations, then verify it with a probe.

## Where to look

- `pom.xml` / `build.gradle(.kts)` → packaging (`jar`/`war`), `spring-boot-maven-plugin`,
  `quarkus-maven-plugin`, Java version (`maven.compiler.release`).
- `application.yml` / `application-*.properties` → `server.port`, `spring.datasource.url`,
  `spring.rabbitmq.*`, profiles (`spring.profiles.active`).
- `src/main/resources/bootstrap.{yml,properties}` when config comes from a config server.
- Entry class: `@SpringBootApplication`, `SpringApplication.run(`, `@QuarkusMain`.
- Docker: `Dockerfile`, `docker-compose*.yml` (`ports:`, `depends_on`, environment).

## Deriving the launch entry

| Signal                                   | Start command                                  | Port source                    |
| ---------------------------------------- | ---------------------------------------------- | ------------------------------ |
| Maven wrapper present                    | `./mvnw spring-boot:run` (dev)                 | `server.port`, default `8080`  |
| built jar in `target/` or `build/libs/`  | `java -jar <artifact>.jar`                     | same                           |
| Gradle + bootRun                         | `./gradlew bootRun`                            | same                           |
| multi-module                             | launch the module whose pom has the boot plugin | same                          |

Health check: with actuator, `/actuator/health` (confirm `management.endpoints.web.exposure.include`);
otherwise `/{context-path}/` and record that no health endpoint was proven.

## Common failure modes

- Java version mismatch between build file and the JVM on the machine (record both).
- Profile-specific config: launching without `--spring.profiles.active` may point at the wrong DB.
- Config server / Nacos / Apollo dependency: the service cannot boot offline — record as a blocker.
- Port already taken by a previous run (check before blaming the code).

## Signals that belong in the runtime contract

- `env[]`: every required variable with **no secret value**, only the key and where it is read.
- `ports[]`: `server.port` or the compose mapping, noting which one is authoritative.
- `dependencies[]`: DB / MQ / registry, each with the config key that proves it.
- `risks[]`: profile defaults, external config servers, and anything only verifiable at runtime.
