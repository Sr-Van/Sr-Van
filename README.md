<h1 align="center">Hi, I'm Vanderson Erlan 👋</h1>
<p align="center">
  <b>Python & AI Engineer</b> · LLM pipelines and back-ends · Freelance developer<br>
  📍 Fortaleza, Brazil · open to remote work
</p>

<p align="center">
  <a href="https://portfolio-vandev.digital"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/vanderson-erlan/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

### 🧑‍💻 About me

I build Python systems that put AI models to work: pipelines that combine speech, vision and LLMs, and the APIs that serve them.

- 🤖 I connect models to real products: **Whisper** for transcription, **OpenCV** for vision, and LLMs through any **OpenAI-compatible** provider
- ⚙️ I build back-ends with **FastAPI** and **Flask** on top of **PostgreSQL** and **MongoDB**
- 💻 I come from front-end: **TypeScript** is the language I have used the most, so I also build the interface people use, with **Angular**, **Astro** and **Tailwind CSS**
- 💼 I build websites and web apps for freelance clients
- 🎓 Computer Science student

---

### 🎬 Featured: [Auto Cut Video](https://github.com/Sr-Van/auto-cut-video)

An open source desktop app (PySide6) that turns long YouTube and Twitch videos into vertical 9:16 clips. An LLM picks the moments most likely to go viral, based on rules the user writes.

```mermaid
flowchart LR
    A[Video URL] --> B[yt-dlp<br>audio only]
    B --> C[faster-whisper<br>local transcription]
    C --> D[LLM<br>picks the best moments]
    D --> E[yt-dlp<br>downloads only those parts]
    E --> F[OpenCV + YuNet<br>scenes + active speaker]
    F --> G[FFmpeg on GPU<br>9:16 clips + subtitles]
```

- **Works with any model provider:** any OpenAI-compatible API (Gemini, DeepSeek, GPT, OpenRouter), with model fallback, key rotation and a disk cache to avoid repeated calls
- **Downloads only what it needs:** it fetches the audio first and pulls only the selected segments from the video
- **Follows who is talking:** OpenCV + YuNet track faces and match lip movement against the audio timestamps to keep the active speaker in frame
- **Fast rendering:** parallel FFmpeg renders that pick up the available GPU (NVENC/QSV/AMF), with several caption styles
- **Tested:** automated test suite with pytest

---

### 🚀 Other projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**AI Email Classifier**](https://github.com/Sr-Van/projeto-ia-monorepo) · [live](https://projeto-ia-monorepo.vercel.app) | Classifies emails (text, PDF or TXT) as productive or not and suggests a reply | Python, Flask, Google Gemini, Docker |
| [**Rota Financeira API**](https://github.com/Sr-Van/rota_fin_api) · [live](https://rota-fin-api.vercel.app) | REST API for a finance app for ride-hailing drivers, with JWT auth and Google OAuth | FastAPI, PostgreSQL, SQLAlchemy |
| [**Rota Financeira**](https://github.com/Sr-Van/rota-financeira) · [live](https://rota-financeira-mu.vercel.app) | The web app that uses the API above | Angular, Tailwind CSS |
| [**Fleesh Studios**](https://github.com/Sr-Van/fleesh-studio) · [live](https://fleesh-studio.vercel.app) | Portfolio site for an art studio (freelance) | Astro, Tailwind CSS |

---

### 🛠️ Tech stack

**AI & back-end**

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,flask,opencv,postgres,mongodb,sqlite&theme=dark" alt="AI and back-end stack">
</p>
<p>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/OpenRouter-6566F1?style=for-the-badge&logo=openrouter&logoColor=white" alt="OpenRouter">
</p>

**Front-end**

<p>
  <img src="https://skillicons.dev/icons?i=angular,ts,js,tailwind,astro&theme=dark" alt="Front-end stack">
</p>

**Tools**

<p>
  <img src="https://skillicons.dev/icons?i=git,github,docker,vercel,vscode&theme=dark" alt="Tools">
</p>

---

<p align="center">
  📫 Want to talk? The best way to reach me is on <a href="https://www.linkedin.com/in/vanderson-erlan/">LinkedIn</a>.
</p>
