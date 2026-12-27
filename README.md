# Polaris-Server

## Overview

Polaris-Server is the C++ orchestration and data-collection service for Polaris test runs. It offers gRPC (port 50051) and REST (port 8080) interfaces and stores data in PostgreSQL.

## How it fits

![How Polaris-Server fits in](docs/diagrams/system.drawio.svg)

Polaris-Client connects to it over gRPC and Polaris-Dashboard calls its REST API. It builds against the protos in Polaris-HAL.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
