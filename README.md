# ParkSmart — Smart IoT Parking Management System

ParkSmart connects a React web app, backend services, and ESP32 parking devices to manage the parking flow from finding and booking a space through gate check-in, payment, and check-out. AI services handle license plate recognition, banknote classification, parking slot detection, and chatbot support; a Unity digital twin can exercise the flow without physical hardware.

Graduation thesis · Ho Chi Minh City Open University · 2026  
Author: Nguyen Hai Minh

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/02-user-dashboard.png" alt="User dashboard" width="100%"><br>User dashboard</td>
    <td width="50%"><img src="docs/screenshots/03-booking.png" alt="Parking booking" width="100%"><br>Booking</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/04-map.png" alt="Parking map" width="100%"><br>Parking map</td>
    <td><img src="docs/screenshots/06-support-chatbot.png" alt="Support chatbot" width="100%"><br>Support chatbot</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/07-payment.png" alt="Payment screen" width="100%"><br>Payment</td>
    <td><img src="docs/screenshots/08-admin-dashboard.png" alt="Admin dashboard" width="100%"><br>Admin dashboard</td>
  </tr>
</table>

## Highlights

- Four AI modules: license plate OCR, banknote classification, slot detection, and an LLM chatbot with retrieval-augmented generation (RAG).
- Ten backend microservices built with Django REST Framework, FastAPI, and Go; RabbitMQ carries events and a Go WebSocket service pushes live updates.
- Four ESP32 edge devices cover gate entry and exit, slot verification, and cash payment.
- A Unity 2022.3 LTS digital twin tests the parking flow against the backend over HTTP and WebSocket.
- A React 18 progressive web app uses TypeScript, Vite, Redux Toolkit, Tailwind CSS, and shadcn/ui for user and admin interfaces.

## Architecture

The web app, ESP32 devices, and Unity simulator connect to the backend through an API gateway. The backend contains these ten services:

| Service | Role |
| --- | --- |
| `gateway-service-go` | API entry point, session authentication, and rate limiting |
| `auth-service` | Accounts, sign-in, and Google OAuth |
| `booking-service` | Reservations and scheduled booking work |
| `parking-service` | Parking lots, floors, zones, and slots |
| `vehicle-service` | Vehicle records |
| `notification-service-fastapi` | Email and notification delivery |
| `payment-service-fastapi` | MoMo, VNPay, and QR payment flows |
| `ai-service-fastapi` | Plate, banknote, and slot image processing |
| `chatbot-service-fastapi` | Gemini chatbot with RAG |
| `realtime-service-go` | WebSocket updates |

MySQL stores application data, Redis supports caching and sessions, and RabbitMQ distributes asynchronous events.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Redux Toolkit, Tailwind CSS, shadcn/ui |
| Backend | Django REST Framework, FastAPI, Go with Gin |
| AI and search | PyTorch, YOLOv8, EfficientNetV2-S, Siamese networks, One-Class SVM, Gemini, ChromaDB, sentence-transformers |
| Data and messaging | MySQL 8, Redis, RabbitMQ |
| Devices and simulation | ESP32, Unity 2022.3 LTS, C# |
| Infrastructure | Docker Compose, Nginx, Cloudflare Tunnel and Pages, GitHub Actions |

## Repository structure

| Folder | Contents |
| --- | --- |
| `backend-microservices/` | Backend services, Docker Compose files, and seed scripts |
| `spotlove-ai/` | React PWA frontend |
| `hardware/` | ESP32 and Arduino firmware |
| `ParkingSimulatorUnity/` | Unity digital twin project |
| `infra/` | Nginx and Cloudflare configuration |
| `scripts/` | Local deployment scripts |
| `docs/` | Architecture notes, thesis reports, and screenshots |

## Getting started

Docker Compose, Node.js, and npm are needed for the local web flow. From the repository root, copy the backend environment template and set `DB_USER`, `DB_PASSWORD`, `SECRET_KEY`, `GATEWAY_SECRET`, `RABBITMQ_USER`, and `RABBITMQ_PASS` to local values:

```bash
cd backend-microservices
cp .env.example .env
docker compose up -d --build
docker compose ps
```

Start the frontend in a second terminal from the repository root:

```bash
cd spotlove-ai
cp .env.example .env
npm ci
npm run dev
```

Open `http://localhost:8080`. The Vite development server proxies API requests to the gateway on port 8000 and WebSocket traffic to the realtime service on port 8006. External payment, email, OAuth, and chatbot integrations require their own credentials in the environment files.

For the digital twin, open `ParkingSimulatorUnity/` in Unity 2022.3.62f3. Its supporting seed scripts are `backend-microservices/seed_unity_test_data.py` and `backend-microservices/seed_unity_slots.py`.

## Documentation

- [Architecture notes and decisions](docs/architecture/)
- [Thesis reports](docs/thesis/)
- [Vietnamese README](README.vi.md)

More projects: https://nguyenhaiminh.com
