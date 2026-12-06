# SnapClass 📸

### AI-Powered Attendance System

Making classroom attendance faster, smarter, and hands-free using Face Recognition & Voice Identification.

## About the Project

SnapClass is a Streamlit-based web application that automates classroom attendance using AI. Teachers can take attendance by uploading a class photo or a bulk audio recording. Students self-register with their face and voice, and the system identifies them automatically.

**No roll calls. No manual entry. Just snap and go.**

## Features

- 🧑‍🏫 **Teacher Portal:** Register/login, create subjects, take attendance via face or voice
- 🧑‍🎓 **Student Portal:** Self-register with face photo and voice sample, enroll in subjects via QR code
- 📸 **Face Recognition:** dlib + SVM classifier on 128-dimensional face embeddings
- 🎙️ **Voice Identification:** Resemblyzer speaker embeddings with cosine similarity matching
- 📊 **Attendance Records:** Per-subject attendance logs with session history
- 🔗 **QR Code Enrollment:** Teachers share a join link/QR; students auto-enroll on scan
- ☁️ **Cloud Backend:** Supabase (PostgreSQL) stores users, embeddings, subjects and logs
- 🔒 **Secure Auth:** Passwords hashed with bcrypt

## Tech Stack

| Area | Tools |
|---|---|
| Frontend & App | Streamlit |
| Face Recognition | dlib, face_recognition_models, scikit-learn (SVM) |
| Voice Recognition | Resemblyzer, librosa |
| Database | Supabase (PostgreSQL) |
| Image Processing | Pillow, NumPy |
| Authentication | bcrypt |
| QR Code Generation | segno |

## Project Structure

```
snapclass_deploy/
├── app.py
├── requirements.txt
├── assets/
│   ├── teacher.png
│   ├── student.png
│   └── download.png
└── src/
    ├── screens/
    │   ├── home_screen.py
    │   ├── teacher_screen.py
    │   └── student_screen.py
    ├── pipelines/
    │   ├── face_pipeline.py
    │   └── voice_pipeline.py
    ├── componets/
    │   ├── header.py
    │   ├── subject_card.py
    │   ├── dialog_create_subject.py
    │   ├── dialog_share_subject.py
    │   ├── dialog_enroll.py
    │   ├── dialog_auto_enroll.py
    │   ├── dialog_add_photo.py
    │   ├── dialog_attendance_results.py
    │   └── dialog_voice_attendance.py
    ├── ui/
    │   └── base_layout.py
    └── database/
        ├── config.py
        └── db.py
```

## Database

The system uses **Supabase (PostgreSQL)** as the backend.

- **teachers:** teacher accounts and authentication details
- **students:** student profiles with face and voice
