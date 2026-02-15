# KrishiMitra AI 🌾

**AI-Powered Rural Intelligence System using AWS**

---

## Overview

KrishiMitra AI is a serverless AI-powered rural decision support platform designed to help farmers make smarter agricultural and market decisions using image analysis, voice interaction, and real-time market intelligence.

This system leverages AWS AI and serverless technologies to provide scalable, multilingual, and low-bandwidth optimized agricultural assistance.

---

## Problem Statement

Farmers lose up to **20–30% income annually** due to:

* Lack of real-time mandi price visibility
* Delayed crop disease identification
* Limited access to agricultural experts
* Language and literacy barriers
* Poor internet connectivity

KrishiMitra AI solves these challenges using AWS AI.

---

## Key Features

### 🌿 Crop Disease Detection

* Upload crop images
* Detect diseases using Amazon Rekognition
* Get treatment recommendations via Amazon Bedrock

### 📈 Market Price Intelligence

* Real-time mandi prices
* 7-day AI price predictions using Amazon Forecast
* Best mandi recommendations

### 🎤 Voice-Based Interaction

* Supports Hindi, Tamil, Telugu, Marathi, Kannada
* Speech-to-text using Amazon Transcribe
* Voice response using Amazon Polly

### 📍 Location-Based Recommendations

* Find nearest mandis
* Find buyers for crops
* Distance-based ranking

### 🌦 Weather-Based Advisory

* Weather forecasts
* Crop-specific recommendations
* Extreme weather alerts

### 📶 Low Bandwidth Optimization

* Compressed images
* Compressed audio
* Offline request queue

---

## AWS Services Used

* Amazon Bedrock (AI reasoning)
* Amazon Rekognition (Image analysis)
* Amazon Forecast (Price prediction)
* Amazon Transcribe (Speech-to-text)
* Amazon Polly (Text-to-speech)
* AWS Lambda (Serverless compute)
* Amazon DynamoDB (Database)
* Amazon S3 (Storage)
* Amazon API Gateway (API layer)
* Amazon CloudFront (Content delivery)

---

## Architecture

Serverless architecture using AWS services ensures:

* High scalability
* Low cost
* Fast response time
* Automatic scaling

See design.md for detailed architecture.

---

## Repository Structure

```
KRISHI-MITRA-AI/
│
├── requirements.md    # System requirements
├── design.md          # System architecture and design
├── README.md          # Project overview
```

---

## Hackathon Prototype Scope

This project is developed as a hackathon prototype using public and synthetic datasets.

It demonstrates:

* AWS AI integration
* Serverless architecture
* Scalable rural AI solution

---

## Future Improvements

* Mobile application
* Real-time farmer marketplace
* IoT sensor integration
* Advanced ML prediction models

---

## Team

Team Size: 2
Hackathon Project Submission

---

## Impact

KrishiMitra AI can help increase farmer income, reduce crop losses, and improve rural agricultural decision making using AI.

---

## License

Hackathon Prototype – Educational and Demonstration Use
