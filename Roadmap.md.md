# 🚀 Project Roadmap & Upcoming Features

This roadmap outlines completed milestones and upcoming enhancements for the Vocabulary Automation project. The goal is to make vocabulary learning interactive, AI-powered, and multi-modal (PDF, voice, quizzes).

---

## ✅ Completed

- 🧠 **Story Generation using GPT**  
  - General and software-specific stories from vocab words.

- 🔊 **Audio Narration with OpenAI TTS**  
  - Generate and store daily audio files.

- 📄 **PDF Generation and S3 Storage**  
  - Generate daily PDF files with vocab + story and upload to S3.

- 📬 **Gmail SMTP Integration**  
  - Send daily email with vocab list, story, and PDF.

- 📞 **Twilio Voice Calls**  
  - Call the user and play the daily audio story.

- 🔁 **Repeat-safe Batch Logic**  
  - Store batch metadata in PostgreSQL to avoid regenerating PDF/audio on the same day.

---

## 🔧 In Progress

- 🌐 **React Front-End**
  - Trigger batch/email/call on-demand.
  - Show quiz results and streak stats.

- 🤖 **Telegram Bot Integration**
  - Commands like `/today`, `/quiz`, `/summary`.
  - Trigger batch or fetch vocabulary from Telegram.

- 🔐 **OAuth2 Authentication**
  - Support both:
    - Client Credentials (for bots/scripts)
    - Authorization Code Flow (for users via UI)

- 🔍 **Daily Usage Tracking & Logs**
  - Store logs in PostgreSQL (email status, call duration, etc.)

---

## 📝 Coming Soon

- 🧩 **AI-Generated Vocabulary Quizzes**
  - Generate multiple-choice questions (MCQs) from daily vocab.
  - Include synonyms, fill-in-the-blanks, and sentence completion.
  - Return results via Telegram or Email.

- 🧠 **Adaptive Quiz Engine**
  - Repeat missed words in future quizzes.
  - Use Redis cache to store quiz scores per user.

- 💬 **Voice Assistant Quiz Mode**
  - Ask quiz questions via Twilio call.
  - Accept verbal answers via Twilio + Speech Recognition.
  - Return results via SMS/email.

- 🗃 **Redis Cache Integration**
  - Store vocab quiz history and session scores.

- 🧪 **Unit Testing**
  - Add test coverage for all services (`VocabService`, `SendBatchService`, etc.)

- 🏗 **Entity Framework Migration**
  - Move to EF Core for better DB management and schema evolution.

---

## ☁️ DevOps and Scaling Goals

- 🛠 **Terraform Deployment to AWS**
  - Infrastructure as code for deploying to EC2 / EKS / S3.

- 🪄 **Kafka Integration (Future Event Triggers)**
  - Topic-based flow for: `story.created`, `audio.generated`, `email.sent`.

- 🔍 **Elasticsearch Integration**
  - Make vocab, quizzes, and stories searchable via API.

- 🧵 **Cassandra (for Large-Scale Word Logs)**
  - Scalable storage for future personalization use cases.

---

## 💡 Long-Term Vision

- 👨‍🎓 Learning Dashboard with user streaks, quiz history
- 📊 Weekly report of progress
- 🔁 Feedback loop for missed questions
- 🧩 Spaced repetition learning system (SRS)
