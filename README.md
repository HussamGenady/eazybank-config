# eazybank-config

Central configuration repository for the EazyBank microservices platform.
Read by **Spring Cloud Config Server** at startup.

## File naming convention

| File | Served to |
|---|---|
| `application.yml` | All services — shared defaults |
| `{service}.yml` | That service, all profiles |
| `{service}-dev.yml` | That service, `dev` profile only |
| `{service}-prod.yml` | That service, `prod` profile only |

## Services covered

| Service name | application.name |
|---|---|
| Eureka Server | `eurekaserver` |
| API Gateway | `gateway` |
| Accounts | `accounts` |
| Loans | `loans` |
| Cards | `cards` |

## How to activate a profile

Pass `SPRING_PROFILES_ACTIVE=dev` (or `prod`) as an environment variable when starting the service or in `docker-compose.yml`.

## Security note

Production credentials are **never stored here**. The `*-prod.yml` files reference environment variables (e.g. `${ACCOUNTS_DB_URL}`) that must be injected at runtime via your secrets manager or CI/CD pipeline.
