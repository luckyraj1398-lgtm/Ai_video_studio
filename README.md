# Ai_video_studio
Description: “AI-powered video generation &amp; editing studio”
mkdir -p backend/frontend/infra .github/workflows/ai-video-studio/
├─ backend/
├─ frontend/
├─ infra/
└─ .github/workflows/
cat > .env.example <<'EOF'
OPENAI_API_KEY=
STORAGE_PROVIDER=s3
S3_BUCKET=
S3_ACCESS_KEY=
S3_SECRET_KEY=
DATABASE_URL=sqlite:///data/dev.db
EOF
cd backend
cat > requirements.txt <<'EOF'
fastapi
uvicorn[standard]
python-multipart
pydantic
aiofiles
boto3
moviepy
ffmpeg-python
requests
EOF
cat > app.py <<'EOF'
from fastapi import FastAPI, UploadFile, File, BackgroundTasks
from pathlib import Path
import shutil, uuid, subprocess

app = FastAPI()
STORAGE = Path("./storage")
STORAGE.mkdir(exist_ok=True)

@app.post('/api/upload')
async def upload_video(file: UploadFile = File(...), background_tasks: BackgroundTasks = None):
    job_id = str(uuid.uuid4())
    out_path = STORAGE / f"{job_id}_{file.filename}"
    with open(out_path, 'wb') as f:
        shutil.copyfileobj(file.file, f)
    background_tasks.add_task(process_video, str(out_path), job_id)
    return {"job_id": job_id}

def process_video(path: str, job_id: str):
    out = path.replace('.', '_processed.')
    cmd = ["ffmpeg", "-y", "-i", path, "-vf", "scale=1280:-2", out]
    subprocess.run(cmd, check=True)
EOF
cat > Dockerfile <<'EOF'
FROM python:3.11-slim
WORKDIR /app
RUN apt-get update && apt-get install -y ffmpeg build-essential && rm -rf /var/lib/apt/lists/*
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
EOF
cd ..
cat > infra/docker-compose.yml <<'EOF'
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend/storage:/app/storage
EOF
cat > .github/workflows/ci.yml <<'EOF'
name: CI
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install backend dependencies
        run: |
          cd backend
          pip install -r requirements.txt
      - name: Test backend build
        run: |
          docker build -t ai-video-studio-backend ./backend
EOF


https://github.com/user-attachments/assets/6c4c5377-e744-4707-9bf6-83f115a25d1a


git add .
git commit -m "Initial AI Video Studio setup"
git push origin main
