<p align="center"><img src="docs/brand/rekasurya-logo.png" alt="Rekasurya logo" width="220"></p>

# Rekasurya: maintenance platform for solar street lights

[![CI](https://github.com/Baal255/rekasurya/actions/workflows/ci.yml/badge.svg)](https://github.com/Baal255/rekasurya/actions/workflows/ci.yml)

Solar street lights often stay broken because nobody knows which part failed until a crew goes up. Rekasurya reads the power on the panel, battery and lamp lines, names the likely faulty part, and turns that into a work order with the right spare part.

Built for the UNS Innovation Hackathon 2026. **Live demo: [rekasurya.vercel.app](https://rekasurya.vercel.app)**

![Operations console with fleet status and the poles that need attention](docs/visual-qa/after/after-01-overview-desktop.png)

> **What is real and what is simulated.** The demo runs on simulated telemetry from 18 poles in five Solo Raya corridors. It is not connected to field hardware. The citizen report module follows the flow of the ULAS service in Surakarta, but it is not an official integration. The firmware logic is tested on a computer with a mock hardware layer and has not run on the physical board.

## How it works

```mermaid
flowchart LR
    A[Telemetry<br/>panel, battery, lamp] --> B[Fault diagnosis<br/>F1 to F6]
    B --> C[Work order<br/>and spare part]
    C --> D[Technician check-in]
    D --> E[Recovery check<br/>from telemetry]
    E --> F[Energy and<br/>cost impact]
```

A work order can only be verified when telemetry is back to normal. When a whole corridor loses power because of cloud, the platform treats it as weather and opens no work order.

| Code | Fault family |
| :--- | :--- |
| F1 | Solar panel: dirt, shade, open circuit |
| F2 | Battery: ageing, low-voltage lockout |
| F3 | Charge controller |
| F4 | Lamp and LED driver |
| F5 | Overheating |
| F6 | Tampering and theft |

## Screens

| Device diagnosis | Work orders |
| :---: | :---: |
| ![Device diagnosis page](docs/visual-qa/after/after-06-device-detail-desktop.png) | ![Work order page](docs/visual-qa/after/after-08-work-orders-desktop.png) |
| **Corridor map** | **Energy calculator** |
| ![Corridor map](docs/visual-qa/after/after-10-map-desktop.png) | ![Energy calculator](docs/visual-qa/after/after-11-energy-desktop.png) |

## Run it locally

You need Node.js 22 or newer.

```bash
npm ci
npm run seed   # build the demo database
npm run dev    # http://localhost:3000
```

Checks, the same ones that run in CI:

```bash
npm run typecheck
npm test
npm run build
g++ -std=c++17 -Ifirmware/include -Ifirmware/src firmware/test/test_firmware_host.cpp -o test_firmware_host && ./test_firmware_host
```

The app uses a built-in rule-based diagnosis by default. Set `REKASURYA_AI_SERVICE_URL` to send telemetry to an external model service that follows the [AI contract](docs/AI_INTEGRATION_CONTRACT.md).

## Repository layout

```
src/app/        pages and REST API (Next.js App Router)
src/lib/        fault diagnosis, work orders, energy calculator, simulator, audit log
firmware/       ESP32 firmware in C++17 with a hardware abstraction layer
tests/          Vitest domain and integration tests
scripts/        demo database and brand asset builders
docs/           technical documents, in Indonesian
```

**Stack:** Next.js 16, React 19, TypeScript, SQLite, Zod, Tailwind CSS 4, Vitest, C++17.

## Documentation

- [Architecture](docs/ARCHITECTURE.md), [API reference](docs/API_DOCUMENTATION.md) and [AI contract](docs/AI_INTEGRATION_CONTRACT.md)
- [Firmware guide](docs/FIRMWARE_GUIDE.md) and [hardware requirements](docs/HARDWARE_REQUIREMENTS_AND_CONFLICTS.md)
- [Design system](docs/DESIGN_SYSTEM.md) and [UX research](docs/RESEARCH_AND_UX_BENCHMARK.md)
- [Test report](docs/TEST_REPORT.md) and [deployment guide](docs/DEPLOYMENT_GUIDE.md)

## Credits

Rekasurya is a team project. The code was written with AI assistance.
