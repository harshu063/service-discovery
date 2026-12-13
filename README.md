# Service Discovery

A Java 21 / Spring Boot 4 Eureka registry for the Event Noti microservices ecosystem.

## Table of contents

- [What does this service do?](#what-does-this-service-do)
- [Services in this project](#services-in-this-project)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [How to run](#how-to-run)
- [Verification](#verification)
- [Current scope](#current-scope)
- [Author](#author)

## What does this service do?

It provides a service-registration and lookup endpoint for discovery-enabled deployments. The local API Gateway currently has static upstream URLs, so this service is optional for the documented local browser/catalog journey. It is not a substitute for health checks, auth, or load testing.

## Services in this project

| Repository | Responsibility |
| --- | --- |
| [API-GATEWAY](https://github.com/harshu063/API-GATEWAY) | Public routing, bearer-token enforcement, optional browser OIDC session. |
| [AuthenticationService](https://github.com/harshu063/AuthenticationService) | OIDC issuer, accounts, registration, sign-in and password recovery. |
| [products-categories-service](https://github.com/harshu063/products-categories-service) | Catalog products/categories backed by MySQL. |
| [order-service](https://github.com/harshu063/order-service) | Customer orders, idempotent creation, order state. |
| [PaymentService](https://github.com/harshu063/PaymentService) | Payment attempts, Stripe checkout/webhooks, payment events. |
| [notification-service](https://github.com/harshu063/notification-service) | Kafka event intake and durable notification inbox; channel delivery is planned. |
| [service-discovery](https://github.com/harshu063/service-discovery) | Optional Eureka service registry. |
| [event-noti-frontend](https://github.com/harshu063/event-noti-frontend) | Browser workspace and operations-console UI. |

## Getting started

Install Java 21 and Maven (or use the checked-in wrapper). No database is required.

```powershell
git clone https://github.com/harshu063/service-discovery.git
cd service-discovery
.\mvnw.cmd test
```

## Configuration

The registry listens on `DISCOVERY_SERVER_PORT` (default 8761). Its [application properties](src/main/resources/application.properties) disable self-registration and registry fetching. Configure Eureka client URLs in participating services separately if enabling discovery.

## How to run

```powershell
.\mvnw.cmd spring-boot:run
```

Open `http://localhost:8761/` for the local Eureka dashboard.

## Verification

```powershell
.\mvnw.cmd test
curl.exe -i http://localhost:8761/
```

A running registry does not prove that other services have registered; inspect the dashboard and client configuration separately.

## Current scope

The Eureka server is implemented. Gateway routes in the local configuration are static; discovery-based routing should be verified and documented before relying on it.

## Author

Harsh Gehlot
