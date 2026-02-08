# API Specification

Base URL: /api  
Authentication: Bearer Token (JWT)

This API is used by the frontend to authenticate users, list lectures accessible to a user
based on group membership, provide lecture viewer data and perform transcript search
with time-based navigation.

---

## 1. Authentication

### POST /auth/login
Authenticates a user and returns an access token.

Access is admin-managed: user credentials are created and assigned by administrators.
Users only perform login.

Request:
{
  "email": "user@example.com",
  "password": "password"
}

Response:
{
  "access": "jwt-access-token"
}

All protected endpoints require the following HTTP header:
Authorization: Bearer <access_token>

---

## 2. Lectures

### GET /lectures
Returns a list of lectures accessible to the authenticated user.
Lecture visibility is determined by group membership.

Response:
[
  {
    "id": "uuid",
    "title": "Introduction to Neural Networks",
    "description": "Basic concepts and terminology"
  }
]

---

### GET /lectures/{lectureId}
Returns detailed information about a lecture for the Lecture Viewer.

Response:
{
  "id": "uuid",
  "title": "Introduction to Neural Networks",
  "description": "Basic concepts and terminology",
  "video_url": "https://presigned-s3-url",
  "summary": {
    "text": "This lecture introduces neural networks and their core ideas."
  }
}

Notes:
- video_url is delivered as a temporary presigned S3 link
- summary may be null or missing if not generated yet

---

## 3. Transcript Search

### POST /lectures/{lectureId}/search
Searches inside the transcript of a lecture and returns matching segments
with timestamps for video navigation.

POST is used because the search request is a structured JSON payload
and may be extended in the future.

Request:
{
  "query": "backpropagation",
  "limit": 20
}

Response:
{
  "hits": [
    {
      "segment_id": "uuid",
      "segment_index": 34,
      "start_seconds": 512.3,
      "end_seconds": 534.1,
      "snippet": "Backpropagation is used to update weights..."
    }
  ]
}

Notes:
- snippet contains approximately 300 characters of surrounding text
- start_seconds and end_seconds are used to seek the video player

---

## 4. Errors

All API errors follow a common response structure.

Response:
{
  "error": {
    "code": "FORBIDDEN",
    "message": "Lecture is not accessible for this user."
  }
}

Common error codes:
- UNAUTHORIZED
- FORBIDDEN
- NOT_FOUND
- BAD_REQUEST

---

## 5. Access Control Rules

- All endpoints require authentication
- Lecture access is granted through group membership
- Users can only access and search lectures assigned to their groups
- Administrative operations are handled via the admin portal
