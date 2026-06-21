# تشغيل A-Eye كـ Project جديد مستقل

هذا الفولدر هو نسخة مستقلة تجمع بين:

- `frontend-backend/` مشروع الواجهة + Node.js/Express backend + Prisma
- `ai-service/` مشروع Python YOLOv8 AI model

الربط بينهم يعمل كالتالي:

```text
AI model يكتشف حادث
        ↓
يرسل POST request إلى backend webhook
        ↓
backend يحفظ Incident في PostgreSQL
        ↓
Dashboard تعرض الحوادث
```

---

## 1) المتطلبات

ثبت على جهازك:

- Node.js 20.19 أو أحدث
- Python 3.10 أو 3.11 أو 3.12 مفضل؛ تجنب 3.14 لو ظهرت مشاكل مع PyTorch/OpenCV
- Docker Desktop لتشغيل PostgreSQL و MinIO
- VS Code اختياري

---

## 2) تشغيل قاعدة البيانات و MinIO

افتح terminal في فولدر:

```bash
cd frontend-backend
```

شغل الخدمات:

```bash
docker compose up -d
```

هذا سيشغل:

- PostgreSQL على `localhost:5432`
- MinIO S3 على `localhost:9000`
- MinIO Console على `http://localhost:9001`

بيانات MinIO:

```text
Username: minioadmin
Password: minioadmin123
```

لو port 5432 مستخدم عندك بالفعل، غيره في `docker-compose.yml` وفي `backend/.env`.

---

## 3) تجهيز backend

افتح terminal داخل:

```bash
cd frontend-backend/backend
```

انسخ ملف البيئة:

Windows CMD:

```cmd
copy .env.example .env
```

PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS/Linux:

```bash
cp .env.example .env
```

ثبت dependencies:

```bash
npm install
```

جهز Prisma client:

```bash
npx prisma generate
```

طبق migrations على PostgreSQL:

```bash
npx prisma migrate deploy
```

لو أول مرة وعايز تتأكد من الداتابيز:

```bash
npx prisma studio
```

شغل backend:

```bash
npm run dev
```

اختبار سريع:

```bash
curl http://localhost:5000/api/health
```

المفروض يرجع JSON فيه `status: ok`.

---

## 4) تجهيز AI service

افتح terminal جديد داخل:

```bash
cd ai-service
```

اعمل virtual environment جديد:

Windows CMD:

```cmd
python -m venv .venv
.venv\Scripts\activate
```

PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

ثبت dependencies:

```bash
pip install -r requirements.txt
```

انسخ ملف البيئة:

Windows CMD:

```cmd
copy .env.example .env
```

PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS/Linux:

```bash
cp .env.example .env
```

تأكد من أهم القيم في `ai-service/.env`:

```env
MODEL_PATH=models/best.pt
VIDEO_PATH=videos/accident43.mp4
BACKEND_WEBHOOK_URL=http://localhost:5000/api/webhooks/ai-detection
AI_WEBHOOK_SECRET=change-this-shared-secret
```

مهم جدًا: قيمة `AI_WEBHOOK_SECRET` هنا لازم تكون نفس القيمة في `frontend-backend/backend/.env`.

شغل AI model:

```bash
python main.py
```

عند اكتشاف حادث، سيحفظ snapshot محليًا ويرسل alert إلى backend.

---

## 5) اختبار الربط يدويًا قبل تشغيل AI

والـ backend شغال، جرّب request مباشر:

Windows CMD:

```cmd
curl -X POST http://localhost:5000/api/webhooks/ai-detection ^
  -H "Content-Type: application/json" ^
  -H "x-ai-webhook-secret: change-this-shared-secret" ^
  -d "{\"type\":\"Accident\",\"severity\":\"high\",\"confidence\":0.91,\"locationName\":\"Alexandria - Corniche\",\"latitude\":31.2156,\"longitude\":29.9553,\"camera\":\"Camera_01\",\"snapshotPath\":\"accidents/test.jpg\",\"videoUrl\":\"videos/accident43.mp4\"}"
```

macOS/Linux/Git Bash:

```bash
curl -X POST http://localhost:5000/api/webhooks/ai-detection \
  -H "Content-Type: application/json" \
  -H "x-ai-webhook-secret: change-this-shared-secret" \
  -d '{
    "type": "Accident",
    "severity": "high",
    "confidence": 0.91,
    "locationName": "Alexandria - Corniche",
    "latitude": 31.2156,
    "longitude": 29.9553,
    "camera": "Camera_01",
    "snapshotPath": "accidents/test.jpg",
    "videoUrl": "videos/accident43.mp4"
  }'
```

لو رجع `success: true` يبقى الربط شغال.

---

## 6) تشغيل الواجهة

افتح الملف:

```text
frontend-backend/index.html
```

أو شغله باستخدام VS Code Live Server.

الواجهة تعتمد على backend APIs مثل:

```text
GET /api/incidents
POST /api/auth/login
```

---

## 7) ترتيب التشغيل الصحيح

افتح 3 terminals:

### Terminal 1

```bash
cd frontend-backend
docker compose up -d
```

### Terminal 2

```bash
cd frontend-backend/backend
npm run dev
```

### Terminal 3

```bash
cd ai-service
.venv\Scripts\activate
python main.py
```

---

## 8) أهم ملفات التعديل

### في AI service

- `config.py`: قراءة الإعدادات من `.env`
- `webhook_client.py`: إرسال detections إلى backend
- `main.py`: تشغيل الموديل + إرسال الحوادث عند اكتشافها
- `.env.example`: قالب إعدادات التشغيل

### في backend

- `routes/webhook.js`: استقبال detections من AI service وحفظها في الداتابيز
- `backend/.env.example`: قالب إعدادات backend
- `docker-compose.yml`: PostgreSQL + MinIO لتشغيل المشروع كنسخة جديدة مستقلة

---

## 9) مشاكل متوقعة وحلها

### مشكلة: Prisma لا يتصل بالداتابيز

تأكد أن Docker شغال:

```bash
docker ps
```

وتأكد أن `DATABASE_URL` في `backend/.env` مطابق للـ PostgreSQL في `docker-compose.yml`.

### مشكلة: PyTorch أو ultralytics لا يتثبتوا

استخدم Python 3.10 أو 3.11 أو 3.12 بدل Python 3.14.

### مشكلة: webhook يرجع 401

معناها أن `AI_WEBHOOK_SECRET` مختلف بين:

- `frontend-backend/backend/.env`
- `ai-service/.env`

### مشكلة: curl يرجع 500

شوف terminal بتاع backend؛ غالبًا المشكلة من database أو Prisma.

