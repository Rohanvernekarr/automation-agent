# VTU Autopilot 

A streamlined, high-performance completion engine for online courses. Designed with a premium monochrome aesthetic and real-time terminal progress reporting.

> **Credits**: Originally developed by [Vikas D Bhat](https://github.com/vikas-bhat-d). Simplified and enhanced for a minimalist "noir" experience.

---

## Quick Start

### 1. Clone & Install
```bash
git clone https://github.com/Rohanvernekarr/automation-agent.git
cd automation-agent
npm install
npm run server
```

### 2. Configure (Optional) You can run without .env file too 
Create a `.env` file in the root if you want to use the CLI or custom API endpoints:
```env
VTU_EMAIL=your@email.com
VTU_PASSWORD=yourpassword
`
KV_REST_API_URL=https://your-url.upstash.io
KV_REST_API_TOKEN=your-token
```

### 3. Launch
#### **Web Dashboard (Recommended)**
Run the server and open your browser:
```bash
npm run server
```
Visit: `http://localhost:3000`

#### **CLI Mode**
Run directly from your terminal:
```bash
npm start
```

---

## Features
- **Minimalist Noir UI**: High-contrast, black-and-white interface for focused work.
- **Persistent Multi-Bar Progress**: See the live completion status of every video in a batch simultaneously.
- **Smart Retries**: Automatic backoff and session management to handle VTU server overloads.
- **Redis Support**: Optional job persistence (Upstash compatible).

## Technical Note
- **Redis**: The system works fine without Redis for local use. Redis is only required if you want to persist job states across server restarts.

---

## Disclaimer
This tool is for educational purposes only. Automated course completion may violate the terms of service of the platform. Use responsibly.
