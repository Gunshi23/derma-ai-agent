# Derma AI Agent 🧴🤖

## Overview
An AI-powered dermatology assistant built using n8n that analyzes skin conditions using both image and text inputs.

## Features
- Image-based skin analysis using Google Gemini
- Text-based dermatology advice
- Automated workflow using n8n
- Webhook-based API system

## How it Works
1. User sends request via webhook
2. If image is present → AI analyzes skin condition
3. If text only → AI gives suggestions
4. Returns structured dermatology report

## Tech Stack
- n8n (workflow automation)
- Google Gemini API (AI analysis)
- Webhooks (API trigger)
- HTTP Requests

## How to Use
1. Import `derma-ai-workflow.json` into n8n
2. Add your Gemini API credentials
3. Activate workflow
4. Send POST request to webhook

## Example Input
```json
{
  "message": "I have acne on my face",
  "image_url": "optional-image-link"
}
