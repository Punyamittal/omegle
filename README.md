![Project Banner](docs/readme-agent/banner.svg)

# UniTalks Load Testing Suite

Load testing for UniTalks using the same structure and scenarios as gingr_2. Uses **WebSocket + JWT** (UniTalks protocol) instead of Socket.IO.

## Overview

- **Validation**: Single connection test
- **Paired Validation**: 2 simultaneous users, matchmaking test
- **Matchmaking**: Core stress test (4 phases)
- **Text Chat**: Text mode with signal simulation
- **Mixed**: 50% text, 30% voice, 20% video

## Quick Start

```bash
# From artillery-tests/
npm install

# Start UniTalks server first (from project root)
# cd .. && cd server && npm run start

# Run validation (recommended first)
npm run test:validation

# Run paired validation
npm run test:paired

# Run full load tests
npm run test:matchmaking
npm run test:text
npm run test:mixed
```

## Target Configuration

Default target: `http://localhost:8080`

Override with `--target`:
```bash
artillery run --target http://localhost:8080 scenarios/validation.yml
```

Or set `TARGET` env var:
```bash
TARGET=http://localhost:8080 npm run test:validation
```

## Protocol Mapping (UniTalks vs gingr_2)

| gingr_2 (Socket.IO) | UniTalks (WebSocket) |
|--------------------|----------------------|
| `io(url)`          | `fetchToken()` + `new WebSocket(wsUrl?token=...)` |
| `emit('joinQueue', mode)` | `send({ type: 'join', mode })` |
| `on('match')`      | `on('message')` → `msg.type === 'matched'` |
| `emit('signal', ...)` | `send({ type: 'signal', signalType: 'ice', data })` |
| `emit('message', ...)` | `send({ type: 'signal', ... })` (text uses signaling) |

## Metrics

Same custom metrics as gingr_2:
- `connection.success`, `matchmaking.success`, `matchmaking.timeout`
- `text.connection.success`, `text.match.success`, `text.message.sent`
- `voice.connection.success`, `voice.match.success`, `voice.signal.sent`
- `video.connection.success`, `video.match.success`, `video.signal.sent`
- `matchTime`, `text.matchTime`, `voice.matchTime`, `video.matchTime`

## Reports

```bash
# Generate HTML report (after running a test with --output)
artillery run scenarios/matchmaking.yml --output reports/last-run.json
npm run report
```
# omegle

## Setup Guide

### Backend Setup

_From `README.md`:_


```bash
# From artillery-tests/
npm install

# Start UniTalks server first (from project root)
# cd .. && cd server && npm run start

# Run validation (recommended first)
npm run test:validation

# Run paired validation
npm run test:paired

# Run full load tests
npm run test:matchmaking
npm run test:text
npm run test:mixed
```

## System Architecture

High-level system design, data flows, API map, and workflow pipelines derived from the repository structure.

### System Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        user["User / Operator"]
        api_client["API / CLI Client"]
    end

    subgraph Core["omegle/ — Application Core"]
    end

    subgraph Data["Data & Artifacts"]
        datasets["Datasets · JSON · CSV"]
    end

    subgraph Charts["Metrics & Dashboard Charts"]
        risk_trajectory["Risk trajectory chart"]
        attack_stats["Attack detection stats"]
        eval_metrics["Evaluation metrics"]
        benchmark_p99["Benchmark p99 chart"]
    end

    user --> api_client
    api_client --> Core
    Core --> risk_trajectory
    risk_trajectory --> user
```

### Data Flow & Charts Pipeline

```mermaid
flowchart LR
    U["User / Event"] --> IN["Untrusted Input"]

    subgraph Pipeline["Processing Pipeline"]
        p0["Input"]
        p1["Processing"]
        p2["Output"]
        p0 --> p1
        p1 --> p2
    end

    subgraph Metrics["Metrics & Chart Feeds"]
        risk_trajectory["Risk trajectory chart"]
        attack_stats["Attack detection stats"]
        eval_metrics["Evaluation metrics"]
        benchmark_p99["Benchmark p99 chart"]
    end

    IN --> p0
    p2 --> OUT["Authorized Output"]
    OUT --> U
    p2 --> risk_trajectory
    risk_trajectory --> U
```

### Component & API Map

```mermaid
graph LR
    subgraph App["Application Components"]
        main["main<br/>Main"]
    end
```
