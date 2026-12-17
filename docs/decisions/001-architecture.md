# ADR-001: Initial Application Architecture

## Status

Accepted

## Context

The project requires a functional e-commerce application
that supports practical cloud, DevOps and SRE learning.

Starting with numerous microservices would introduce
distributed system complexity before the core application
and business requirements are validated.

## Decision

Start with a modular monolith using:

- React and TypeScript for the frontend.
- Python and FastAPI for the backend.
- PostgreSQL for persistent storage.
- REST APIs for application communication.
- A monorepo for initial source code management.

Introduce Redis, RabbitMQ and independently deployable
services progressively when justified by requirements.

## Alternatives Considered

- Microservices from the beginning.
- Serverless-first architecture.
- Traditional monolithic application.

## Benefits

- Faster initial development.
- Simpler local testing.
- Reduced operational complexity.
- Lower infrastructure costs.
- Clear application module boundaries.
- Incremental migration towards distributed architecture.

## Trade-offs

- Application modules initially share a deployment lifecycle.
- Independent scaling is limited at the beginning.
- Service extraction may require additional engineering work.

## Review Criteria

Revisit this decision when independent scaling,
deployment isolation or fault isolation becomes necessary.
