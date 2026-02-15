# Design Document: KrishiMitra AI

## Overview

KrishiMitra AI is a serverless, AI-powered rural decision support system built on AWS infrastructure. It helps farmers and rural traders make better decisions using crop disease detection, market price intelligence, voice interaction, mandi discovery, and weather advisories. The system is optimized for low-bandwidth rural environments and multilingual users across India.

### Hackathon Prototype Disclaimer

This system is developed as a hackathon prototype using synthetic and publicly available datasets. It demonstrates feasibility and real-world impact using AWS AI services. Performance, scalability, and accuracy targets reflect prototype-level validation, not production guarantees.

---

## Design Goals

1. Accessibility: Support low bandwidth rural environments  
2. Scalability: Handle up to 500 concurrent users suitable for hackathon prototype scale  
3. Accuracy: Provide disease detection accuracy above 85%  
4. Performance: Respond to queries within 2–5 seconds  
5. Cost Efficiency: Use serverless architecture to minimize cost  
6. Security: Protect user data using encryption and authentication  

---

## Key Design Decisions

- Use AWS managed AI services (Bedrock, Rekognition, Forecast, Transcribe)
- Use AWS Lambda for serverless compute
- Use DynamoDB for fast NoSQL storage
- Use S3 for image and audio storage
- Use API Gateway for secure routing
- Deploy in AWS Mumbai region (ap-south-1)

---

## Architecture Overview

### High Level Flow

User Device  
→ CloudFront  
→ API Gateway  
→ Lambda Functions  
→ AWS AI Services  
→ DynamoDB Storage  
→ Response to User  

---

## Core Components

---

### 1. API Gateway

Purpose:
- Entry point for all user requests
- Authentication and routing
- Rate limiting

Endpoints:

POST /api/v1/disease/detect  
GET /api/v1/prices/{crop}  
POST /api/v1/voice/query  
GET /api/v1/mandis/nearby  
GET /api/v1/weather/forecast  
POST /api/v1/users/profile  

Authentication:
- AWS Cognito JWT authentication

Rate Limit:
- 100 requests per minute per user

---

### 2. Disease Detection Service

Lambda Function: disease-detection-handler

Workflow:

1. User uploads crop image  
2. Image stored in S3  
3. Rekognition analyzes disease  
4. Bedrock generates treatment recommendation  
5. Result stored in DynamoDB  
6. Response returned  

Output Example:

{
 "disease": "Leaf Blight",
 "confidence": 92,
 "severity": "medium",
 "treatment": "Apply fungicide spray within 3 days"
}

Prototype Scope:
- Supports wheat, tomato, cotton crops

---

### 3. Market Price Intelligence Service

Lambda Function: market-price-handler

Workflow:

- Fetch mandi price from public dataset
- Forecast future price using AWS Forecast
- Bedrock generates recommendation

Output Example:

{
 "crop": "wheat",
 "currentPrice": 2200,
 "predictedPrice": 2350,
 "trend": "rising"
}

Prototype Scope:
- Supports 5 nearby mandis

---

### 4. Voice Interaction Service

Lambda Function: voice-handler

Workflow:

1. User submits voice input
2. AWS Transcribe converts speech to text
3. Bedrock processes query
4. AWS Polly generates speech response

Supported Languages (Prototype):

- Hindi
- English

---

### 5. Weather Advisory Service

Lambda Function: weather-handler

Workflow:

- Fetch weather data from public API
- Bedrock generates crop advisory
- Return recommendations

Example Output:

{
 "alert": "Heavy rainfall expected",
 "recommendation": "Delay pesticide spraying"
}

---

### 6. Location and Mandi Service

Purpose:

- Find nearest mandis
- Suggest buyers

Implementation:

- DynamoDB stores mandi locations
- Return nearest 5 mandis based on user location

---

## Data Storage Design

### DynamoDB Tables

Users Table

- userId (Primary Key)
- language
- crops
- location

Disease Table

- detectionId
- userId
- disease
- confidence
- timestamp

Price Table

- crop
- mandi
- price
- timestamp

Mandi Table

- mandiId
- name
- location
- crops

---

### S3 Storage

krishimitra-images

- stores uploaded crop images

krishimitra-audio

- stores voice inputs and outputs

krishimitra-data

- stores synthetic datasets

---

## Low Bandwidth Optimization

Client Side:

- Resize images to max 800x600 pixels
- Compress images under 200 KB

Server Side:

- Enable gzip compression
- Cache frequent responses

Low Bandwidth Mode:

- Text-only responses
- Smaller data payload
- Offline queue support

---

## Multilingual Support

Supported in Prototype:

- Hindi
- English

Future Support:

- Tamil
- Telugu
- Marathi
- Kannada

AWS Bedrock used for translation.

---

## Security Design

Authentication:

- AWS Cognito JWT authentication

Encryption:

- TLS encryption in transit
- DynamoDB encryption at rest

Privacy Protection:

- Synthetic user data only
- No real farmer data stored

---

## Error Handling

Fallback Mechanisms:

If Rekognition fails:

- Return general plant health advice

If Forecast fails:

- Show last known price

If Transcribe fails:

- Allow text input

If network fails:

- Queue request locally

---

## Testing Strategy

### Unit Testing

Tests:

- Input validation
- Response correctness
- Error handling

Coverage Goal:

- Minimum 80%

---

### Integration Testing

Test complete flows:

- Image upload → disease detection
- Price query → forecast generation
- Voice input → response generation

---

### Performance Testing

Load Testing:

- Simulate 500 concurrent users suitable for hackathon prototype validation

Response Time Targets:

- Text query < 2 seconds
- Image processing < 5 seconds
- Voice processing < 3 seconds

Error Rate:

- Less than 2%

---

### Acceptance Testing

Verify:

- Disease detection works
- Price prediction works
- Voice interaction works
- Weather advisory works
- Low bandwidth mode works

---

## Deployment Strategy

Deployment Platform:

- AWS Cloud

Services Used:

- AWS Lambda
- API Gateway
- DynamoDB
- S3
- CloudFront
- Bedrock
- Rekognition
- Forecast
- Transcribe

Source Control:

- GitHub repository

Infrastructure:

- AWS CDK (Infrastructure as Code)

---

## Scalability Design

AWS Lambda automatically scales based on incoming requests.

DynamoDB provides automatic scaling for database operations.

API Gateway handles concurrent API requests.

Prototype tested for:

- Up to 500 concurrent users

---

## Cost Optimization

Use serverless services to avoid idle costs.

Use S3 lifecycle policies to archive unused data.

Use DynamoDB on-demand mode.

Use compressed storage.

---

## Future Improvements

- Support more crops
- Add regional language support
- Build mobile app
- Add offline support
- Add farmer marketplace

---

## Conclusion

KrishiMitra AI provides a scalable, accessible, and AI-powered solution for rural farmers using AWS services. The serverless architecture ensures low cost, high performance, and scalability. The system demonstrates real-world impact and feasibility within hackathon constraints while providing a strong foundation for future expansion.
