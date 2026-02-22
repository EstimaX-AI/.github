## Hi there 👋

EstimaX AI is an AI-powered blueprint estimation platform that automates quantity takeoff and structural measurement extraction from architectural drawings.

The system leverages Computer Vision and Deep Learning models to analyze blueprint PDFs/images, detect structural components (walls, columns, beams, symbols, etc.), extract dimensional data, and generate accurate estimation outputs.

The architecture is built for production scalability using:

FastAPI for high-performance backend APIs

Supabase for authentication, storage, and PostgreSQL database

Render for scalable cloud deployment

Flutter for cross-platform mobile application

EstimaX AI eliminates manual measurement errors, reduces estimation time by up to 70%, and provides structured data outputs for construction cost analysis.

The platform is modular, scalable, and designed for future support of additional symbol classes and custom legend-based self-training models.

```
Frontend
   ↓
Backend (Upload)
   ↓
RabbitMQ (job.created)
   ↓
AI Service
   ↓
RabbitMQ (job.completed)
   ↓
Backend (Store result)
   ↓
Frontend fetches:
   - original_image_url
   - annotated_image_url
   - detections```
