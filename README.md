# Enterprise SAP Laravel — Laravel Rust

> A Laravel-based enterprise operations platform inspired by the structure, discipline, and integrated processes of SAP business systems.

Enterprise SAP Laravel is a modular business application foundation for organisations that need one dependable place to coordinate people, processes, data, and operational decisions. It brings together identity, organisations, administration, audit, integrations, analytics, search, notifications, and background processing in a Laravel application that can be shaped around a company’s operating model.

[Laravel Filament reference](https://github.com/liberusoftware/project-enterprise-sap-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the Rust implementation track for Liberu Enterprise SAP Laravel. It follows Liberu's Laravel-style modular application architecture while using a compiled Rust backend. The Rust application owns domain rules, persistence, authentication, tenancy, authorization, jobs, and web delivery.

The planned runtime is Rust stable with Tokio, Axum and Tower, SQLx or SeaORM, and the Inertia.js v3 server protocol. The existing Inertia React and Vue frontend specifications remain the presentation layer; this repository does not introduce a separate frontend architecture.

## Planned product scope

The following capabilities summarize the Laravel Filament reference application and describe the intended scope for this implementation:

- A Laravel-based enterprise operations platform inspired by the structure, discipline, and integrated processes of SAP business systems.

## Module architecture

Product capabilities are intended to live in independent `module-*-laravel-rust` packages. The project repository composes those modules and owns host-specific configuration, application shell, migrations, and cross-module integration. Modules should depend on public contracts rather than on the host application.

## Repository status

This is a public project skeleton. The README records the product scope and intended runtime direction; application code, migrations, frontend assets, tests, and CI have not yet been added. The scope above is a plan, not a claim of implemented feature parity.

## References

- [Laravel Filament product reference](https://github.com/liberusoftware/project-enterprise-sap-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
