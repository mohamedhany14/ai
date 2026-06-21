# A-Eye AI Model ↔ Backend Integration Guide

## 1. Final architecture

The Python YOLOv8 model runs as a separate AI detection service. The Node.js/Express backend remains the main API and persistence layer.

Final flow:

1. Python service reads a video file or camera feed.
2. YOLOv8 detects vehicles frame by frame.
3. Collision logic checks overlapping vehicle boxes using IoU.
4. When an accident is detected, the Python service saves a snapshot and writes local logs.
5. The Python service sends an HTTP `POST` request to the backend webhook.
6. The backend validates the payload and optional shared secret.
7. The backend creates a Prisma `Incident` record in PostgreSQL.
8. The frontend/dashboard fetches incidents through the existing `/api/incidents` APIs.

This is better than calling Python from Node.js because YOLOv8 inference is CPU/GPU-heavy, Python-native, and should not block the Node.js event loop.

## 2. API contract

Endpoint:

```http
POST /api/webhooks/ai-detection
Content-Type: application/json
x-ai-webhook-secret: <optional shared secret>
```

Request body:

```json
{
  "type": "Accident",
  "severity": "high",
  "confidence": 0.91,
  "locationName": "Alexandria - Corniche (Bibliotheca Area)",
  "latitude": 31.2156,
  "longitude": 29.9553,
  "camera": "Camera_01",
  "snapshotPath": "accidents/accident_1_HIGH_20260522_184400.jpg",
  "videoUrl": "videos/accident43.mp4",
  "detectedAt": "2026-05-22T18:44:00Z",
  "metadata": {
    "source": "A-Eye YOLOv8 service",
    "priority": "CRITICAL",
    "iou": 0.0842,
    "model_confidence": 0.91
  }
}
```

Success response:

```json
{
  "success": true,
  "message": "AI detection received and incident created",
  "incident": {
    "incidentCode": "AI-20260522184400-A1B2",
    "type": "Accident",
    "severity": "high",
    "confidence": 0.91,
    "status": "pending"
  }
}
```

Validation error response:

```json
{
  "success": false,
  "error": "Validation failed",
  "details": ["latitude must be a valid number"]
}
```

Unauthorized response if `AI_WEBHOOK_SECRET` is configured on backend:

```json
{
  "success": false,
  "error": "Invalid or missing AI webhook secret"
}
```

## 3. Files created

AI project:

- `config.py` — loads runtime configuration from environment variables or `.env`.
- `webhook_client.py` — sends detection payloads to the backend webhook with timeout, retry, and cooldown logic.
- `.env.example` — documents required AI service environment variables.

Root integration guide:

- `AI_BACKEND_INTEGRATION_GUIDE.md` — this guide.

## 4. Files modified

AI project:

- `main.py`
  - Replaced hardcoded runtime configuration with `config.py` values.
  - Added `DetectionWebhookClient` initialization.
  - Sends a backend webhook event whenever a snapshot is successfully saved.
  - Preserves existing OpenCV display, local snapshot saving, CSV logs, TXT logs, and alarm behavior.

- `requirements.txt`
  - Added `requests` for HTTP POST calls.
  - Added `python-dotenv` for local `.env` support.

Backend project:

- `backend/routes/webhook.js`
  - Added JSON webhook support without requiring multipart upload.
  - Added optional shared-secret validation using `x-ai-webhook-secret`.
  - Added payload validation.
  - Added automatic `incidentCode` generation if the AI service does not send one.
  - Added safer severity normalization.
  - Maps `snapshotPath`, `snapshotUrl`, or `videoUrl` into the existing `Incident.videoUrl` field because the current Prisma schema has no separate snapshot/metadata columns.

## 5. Required environment variables

Backend `.env`:

```env
AI_WEBHOOK_SECRET=change-this-shared-secret
```

If this variable is empty or missing, the webhook accepts requests without the secret. For production, set it.

AI `.env`:

```env
MODEL_PATH=models/best.pt
VIDEO_PATH=videos/accident43.mp4
LOCATION_NAME=Alexandria - Corniche (Bibliotheca Area)
CAMERA_ID=Camera_01
LATITUDE=31.2156
LONGITUDE=29.9553
BACKEND_WEBHOOK_URL=http://localhost:5000/api/webhooks/ai-detection
AI_WEBHOOK_SECRET=change-this-shared-secret
WEBHOOK_COOLDOWN=10
```

## 6. Install and run

### Backend

```bash
cd a-eye-traffic-command-center-main/backend
npm install
npx prisma generate
npm run dev
```

Backend health check:

```bash
curl http://localhost:5000/api/health
```

### AI service

```bash
cd A_Eye
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
python main.py
```

## 7. Manual webhook test

```bash
curl -X POST http://localhost:5000/api/webhooks/ai-detection \
  -H "Content-Type: application/json" \
  -H "x-ai-webhook-secret: change-this-shared-secret" \
  -d '{
    "type": "Accident",
    "severity": "high",
    "confidence": 0.91,
    "locationName": "Alexandria - Corniche (Bibliotheca Area)",
    "latitude": 31.2156,
    "longitude": 29.9553,
    "camera": "Camera_01",
    "snapshotPath": "accidents/test.jpg",
    "videoUrl": "videos/accident43.mp4",
    "detectedAt": "2026-05-22T18:44:00Z",
    "metadata": {
      "source": "manual curl test",
      "priority": "CRITICAL"
    }
  }'
```

## 8. Current limitations

- The current Prisma `Incident` model does not have a dedicated `snapshotUrl` or `metadata` column, so the integration stores the best available media reference in `videoUrl`.
- The Python service currently sends local snapshot paths, not uploaded images. To make snapshots visible from another machine, add an upload step to S3/MinIO or add a backend endpoint for snapshot upload.
- The AI confidence is based on YOLO box confidence and IoU metadata. For a stronger production score, train/classify accident confidence directly or calibrate the heuristic.
- The current accident logic uses box overlap and center distance. This is a useful prototype, but production accuracy would improve with object tracking, motion vectors, temporal confirmation, and camera-specific calibration.

## 9. Future improvements

- Add `snapshotUrl` and `metadata Json` fields to the Prisma `Incident` model.
- Add a backend `/api/uploads/snapshot` route or allow multipart image upload in the webhook.
- Use a queue such as BullMQ, RabbitMQ, Kafka, or Redis Streams if many cameras send events concurrently.
- Add camera registry configuration so latitude, longitude, camera name, and location are managed centrally instead of environment variables per AI process.
- Add WebSocket/SSE notifications from backend to dashboard for real-time incident updates.
