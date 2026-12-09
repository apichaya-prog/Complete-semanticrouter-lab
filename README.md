# Semantic Router & Guardrail (Zero `if-else` AI Routing)

โปรเจกต์ตัวอย่างสำหรับการสร้างระบบคัดกรองและแยกประเภทคำสั่งอัตโนมัติ (Semantic Router / Guardrail) โดยใช้ **Linear Algebra (Cosine Similarity)** ร่วมกับ **Vector Embedding** แทนการเขียนเงื่อนไข `if-else` แบบดั้งเดิม

## แนวคิดหลัก (Core Concept)
แทนที่จะไล่เขียนกฎดักจับคำศัพท์ทีละคำ (Rule-based) ระบบจะแปลงชุดข้อมูลตัวอย่าง 2 กลุ่มให้กลายเป็น **Centroid Vector** (จุดศูนย์กลางตัวแทนกลุ่ม) จากนั้นเมื่อมีคำสั่งใหม่ที่ไม่เคยเห็นมาก่อน (Unseen Input) วิ่งเข้ามา ระบบจะวัดค่า **Cosine Similarity** เพื่อดูว่าเวกเตอร์ของคำสั่งนั้นทำมุมใกล้เคียงกับกลุ่มใดมากกว่ากัน

* **Model:** `embeddinggemma:latest` (รันแบบ Local ผ่าน Ollama)
* **Tech Stack:** Python, NumPy, Ollama

## โครงสร้างโปรเจกต์ (Project Structure)
```text
semantic-router/
├── datasets/
│   ├── group_a_study.txt      # ชุดข้อมูลอ้างอิงกลุ่มคำสั่งที่อนุญาต (เรื่องเรียน/เขียนโค้ด)
│   └── group_b_offtopic.txt   # ชุดข้อมูลอ้างอิงกลุ่มคำสั่งที่ต้องการบล็อก (นอกเรื่อง/ผิดกฎ)
├── src/
│   └── router.py              # โค้ดคำนวณ Centroid Vector และ Cosine Similarity
└── README.md

วิธีรันโปรเจกต์
ติดตั้ง Ollama และดึงโมเดล: ollama pull embeddinggemma:latest

ติดตั้ง Library: pip install ollama numpy

รันโปรแกรม: python src/router.py