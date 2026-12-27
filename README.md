# LegendIA — Frontend

> **Business / social question:** How can video and audio content be made accessible to deaf and hard-of-hearing people without manual captioning?
>
> **Approach:** A React web interface where anyone uploads a media file and receives AI-generated, synchronized captions back — integrating with a Flask + Whisper/ASR backend — built in partnership with [Associação do Amor Inclusivo (AAI)](https://www.amorinclusivo.org.br/).
>
> **Finding / outcome:** An end-to-end accessibility platform: institutional site for AAI, media upload, automatic transcription, and a player with real-time synchronized captions, responsive across desktop, tablet, and mobile.
>
> **Stack:** React 19.2 · JavaScript (ES6+) · CSS3 (Poppins) · Create React App · Flask/Whisper API integration

## Features
- **Institutional page** — AAI's mission, history, and how to support it
- **Media upload** — video and audio files
- **Automatic transcription** — integration with the backend API (Flask + Whisper/ASR)
- **Synchronized caption player** — captions displayed in real time on the video
- **Responsive design** — desktop, tablet, and mobile

## Run locally
Prerequisites: Node.js 14+, npm or yarn, and the LegendIA backend running at `http://127.0.0.1:5000`.
```bash
git clone https://github.com/DanielRodrigues-prog/LegendIA-FRONTEND.git
cd LegendIA-FRONTEND
npm install
npm start
```

## Author
Daniel Rodrigues — [GitHub](https://github.com/DanielRodrigues-prog) · [LinkedIn](https://www.linkedin.com/in/daniel-rodrigues-10305b239/) · Educational / social license
