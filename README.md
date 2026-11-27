# 🔒 SafeLetter - Private Letter Reader

**Firebase Hybrid AI Hackathon**

Scary official letters (landlord, university, bank) are hard to understand. SafeLetter reads them and explains them in simple English.

## Live Demo
https://safeletter-28a5d.web.app

## What it does
- **Hybrid Inference:** Read Privately uses `InferenceMode.PREFER_ON_DEVICE` (Gemini Nano on-device when available, fallback to Gemini in cloud). Deep Check uses cloud-only for full power.
- Paste any letter, or try a sample (Landlord / University / Bank)
- **Read Privately** - Simple summary: who sent it, deadline, amount, what to do, risk level
- **Deep Check** - 10-year-old explanation, hidden charges / tricky lines, questions to ask, polite reply draft
- Built with Firebase AI Logic + Gemini 3.5 Flash Lite

## How to run locally
1. Clone this repo
2. Open `index.html` with Live Server, or run `firebase serve --only hosting`

## Why it matters
People get rent increase, fee, and bank notices they don't fully understand and lose money. SafeLetter protects them before they sign / pay.
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
