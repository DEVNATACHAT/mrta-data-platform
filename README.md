# MRTA Data & AI Platform (`mrta-data-platform`)

คลังข้อมูลกลาง ระบบท่อส่งข้อมูล และบริการผู้ช่วย AI ภายในองค์กรสำหรับ **MRTA Data Portal**

## โครงสร้างโฟลเดอร์

- **`ai-agent/`** — บริการผู้ช่วย AI ภายในองค์กร (Python + Ollama/Qdrant/SQLite tools) รองรับการสืบค้นข้อมูลตามสิทธิ์ การป้องกันข้อมูลชั้น `ลับมาก` และการปกปิดข้อมูลส่วนบุคคล (PII)
  - `server.py`, `agent.py`, `tools.py`, `build_db.py`, `test_tools.py`
  - `docs/` — เอกสารนโยบายและคู่มือบริการ รฟม. สำหรับ RAG
  - `Dockerfile` — สำหรับรันเป็น container บนพอร์ต `:8787`
- **`demo-data/`** — ชุดข้อมูลตัวอย่างองค์กร รฟม. 42 ชุดข้อมูล (`catalog.json`, `csv/`, `csv-dirty/`, `docs/`)
- **`infra/`** — ไฟล์ตั้งค่า Data Platform Stack (Airflow, Trino, Superset, Keycloak, Qdrant, Ollama, MinIO, PostgreSQL, Redis)

## วิธีทดสอบ AI Agent

```bash
cd ai-agent
python3 -m unittest test_tools.py
```

## Repo ที่เกี่ยวข้อง

- Frontend: `DEVNATACHAT/mrta-web-portal`
- Backend API (Go): `DEVNATACHAT/mrta-api-service`
