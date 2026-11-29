<p align="center">
  <img src="docs/readme/project-art.webp" alt="Roadside sensor capturing a footpath event as evidence" width="220">
</p>

<h1 align="center">FootWatch</h1>

<p align="center"><strong>Carry footpath events from an edge pipeline to a dashboard with an inspectable evidence trail.</strong></p>

FootWatch is a prototype for footpath monitoring. It separates camera and edge processing, the ingestion and queue services, and browser-side views. The backend contract distinguishes live telemetry from confirmed violation events and preserves the evidence completion step.

## Follow the event path

Start at the [edge workspace](edge_ros2/) or the [Objective 3 pipeline](objective_3_footpath/main.py). The [API contract](Backend/services/contracts/openapi.yaml) describes the ingest and query payloads. The [frontend](Frontend/index.html) is separate from the event-processing APIs.

## Develop locally

Use Python 3.11 or later for the backend. Follow the [backend quick start](Backend/README.md) to install requirements and run ingest and query services on ports `8000` and `8001`. The [architecture notes](tech-stack.md) describe the intended AWS deployment and data policy. Use test footage and synthetic records for development.

## Author

**Sole author** [Suraj Kumar](https://github.com/Suraj-creation).
