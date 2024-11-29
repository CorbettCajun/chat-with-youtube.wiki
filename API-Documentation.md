# API Documentation

This document provides detailed information about the Chat with YouTube API endpoints.

## API Reference

Our API documentation is available in OpenAPI (Swagger) format. You can view the full specification in our [openapi.yaml](../api/openapi.yaml) file.

## Authentication

All API endpoints require authentication using an API key. The key should be included in the `X-API-Key` header.

## Endpoints

### Setup Endpoints

#### GET /api/setup
Check the setup status of the application.

**Response:**
```json
{
  "isConfigured": true,
  "missingKeys": []
}
```

#### POST /api/setup
Configure API keys for the application.

**Request Body:**
```json
{
  "openaiKey": "sk-...",
  "pineconeKey": "...",
  "pineconeIndex": "..."
}
```

### YouTube Processing

#### POST /api/youtube/process-channel
Process content from a YouTube channel.

**Request Body:**
```json
{
  "channelUrl": "https://youtube.com/...",
  "maxVideos": 10
}
```

### Chat Interaction

#### POST /api/chat
Send a message to the AI.

**Request Body:**
```json
{
  "message": "What is this video about?",
  "context": {
    "videoId": "..."
  }
}
```

## Error Handling

The API uses standard HTTP status codes:

- 200: Success
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Internal Server Error

## Rate Limiting

- 100 requests per minute per IP
- 1000 requests per day per API key

## Best Practices

1. Always check the response status code
2. Implement proper error handling
3. Use appropriate timeout values
4. Cache responses when possible
5. Follow rate limiting guidelines
