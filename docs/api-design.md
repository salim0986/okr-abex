# API Design Documentation

## Overview

The Abex OKR API provides RESTful endpoints for managing objectives and key results across organizational teams. All endpoints except authentication routes require a valid JWT token passed via the `Authorization: Bearer <token>` header.

## Base URL

```
Development: http://localhost:3000/api
Production: https://your-domain.com/api
```

## Authentication

### Register New User

**Endpoint:** `POST /auth/register`

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "name": "John Doe",
  "role": "employee",
  "organization_id": "uuid",
  "team_id": "uuid"
}
```

**Response:** `201 Created`
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe",
    "role": "employee"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Login

**Endpoint:** `POST /auth/login`

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response:** `200 OK`
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "role": "admin",
    "organization_id": "uuid",
    "team_id": "uuid"
  }
}
```

## Organizations

### Get My Organization

**Endpoint:** `GET /organizations/my`

**Authorization:** All roles

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "name": "Acme Corporation",
  "created_at": "2024-01-15T10:30:00Z"
}
```

### Get Organization Summary

**Endpoint:** `GET /organizations/summary`

**Authorization:** Admin only

**Response:** `200 OK`
```json
{
  "total_teams": 5,
  "total_members": 42,
  "active_objectives": 18,
  "completion_rate": 67.5
}
```

## Teams

### List All Teams

**Endpoint:** `GET /teams`

**Authorization:** Admin only

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "name": "Engineering",
    "lead_id": "uuid",
    "created_at": "2024-01-10T08:00:00Z"
  }
]
```

### Create Team

**Endpoint:** `POST /teams`

**Authorization:** Admin only

**Request Body:**
```json
{
  "name": "Sales Team",
  "lead_id": "uuid"
}
```

**Response:** `201 Created`
```json
{
  "id": "uuid",
  "name": "Sales Team",
  "lead_id": "uuid",
  "organization_id": "uuid",
  "created_at": "2024-01-20T14:22:00Z"
}
```

### Get Team Details

**Endpoint:** `GET /teams/[id]`

**Authorization:** Admin, Team Lead (own team only)

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "name": "Engineering",
  "lead": {
    "id": "uuid",
    "name": "Jane Smith",
    "email": "jane@example.com"
  },
  "member_count": 12,
  "active_objectives": 4
}
```

### Get Team Insights

**Endpoint:** `GET /teams/admin/insights`

**Authorization:** Admin only

**Response:** `200 OK`
```json
[
  {
    "team": "Engineering",
    "lead": "Jane Smith",
    "members": 12,
    "completion": 78,
    "status": "on_track"
  }
]
```

## Objectives

### List Objectives

**Endpoint:** `GET /objectives`

**Authorization:** All roles (filtered by permissions)

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "title": "Improve Customer Satisfaction",
    "description": "Increase NPS score from 45 to 70",
    "team": {
      "id": "uuid",
      "name": "Customer Success"
    },
    "start_date": "2024-01-01",
    "end_date": "2024-03-31",
    "progress": 65,
    "status": "on_track",
    "created_at": "2024-01-01T00:00:00Z",
    "key_results_count": 4
  }
]
```

### Create Objective

**Endpoint:** `POST /objectives`

**Authorization:** Admin, Team Lead

**Request Body:**
```json
{
  "title": "Launch New Product Feature",
  "description": "Ship authentication module by Q1 end",
  "team_id": "uuid",
  "start_date": "2024-01-01",
  "end_date": "2024-03-31"
}
```

**Response:** `201 Created`
```json
{
  "id": "uuid",
  "title": "Launch New Product Feature",
  "description": "Ship authentication module by Q1 end",
  "team_id": "uuid",
  "start_date": "2024-01-01",
  "end_date": "2024-03-31",
  "progress": 0,
  "status": "not_started",
  "created_by": "uuid",
  "created_at": "2024-01-15T10:30:00Z"
}
```

### Get Objective Details

**Endpoint:** `GET /objectives/[id]`

**Authorization:** All roles (if accessible)

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "title": "Improve Customer Satisfaction",
  "description": "Increase NPS score from 45 to 70",
  "team_id": "uuid",
  "start_date": "2024-01-01",
  "end_date": "2024-03-31",
  "progress": 65,
  "status": "on_track",
  "created_by": "uuid",
  "created_at": "2024-01-01T00:00:00Z"
}
```

### Update Objective

**Endpoint:** `PATCH /objectives/[id]`

**Authorization:** Admin, Team Lead (own team)

**Request Body:**
```json
{
  "title": "Updated Objective Title",
  "description": "Updated description",
  "end_date": "2024-04-30"
}
```

**Response:** `200 OK` (returns updated objective)

### Delete Objective

**Endpoint:** `DELETE /objectives/[id]`

**Authorization:** Admin, Team Lead (own team)

**Response:** `204 No Content`

## Key Results

### List Key Results

**Endpoint:** `GET /key-results`

**Authorization:** All roles (filtered by permissions)

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "objective_id": "uuid",
    "title": "Achieve 90% test coverage",
    "target_value": 90,
    "current_value": 72,
    "units": "percentage",
    "assigned_to": "uuid",
    "start_date": "2024-01-01",
    "end_date": "2024-03-31",
    "status": "on_track",
    "created_at": "2024-01-01T00:00:00Z"
  }
]
```

### Create Key Result

**Endpoint:** `POST /key-results`

**Authorization:** Admin, Team Lead

**Request Body:**
```json
{
  "objective_id": "uuid",
  "title": "Reduce page load time",
  "target_value": 2,
  "units": "seconds",
  "start_date": "2024-01-01",
  "end_date": "2024-03-31",
  "assigned_to": "uuid"
}
```

**Response:** `201 Created`

### Get Key Result Details

**Endpoint:** `GET /key-results/[id]`

**Authorization:** All roles (if accessible)

**Response:** `200 OK`
```json
{
  "id": "uuid",
  "objective_id": "uuid",
  "title": "Reduce page load time",
  "target_value": 2,
  "current_value": 3.5,
  "units": "seconds",
  "assigned_to": "uuid",
  "start_date": "2024-01-01",
  "end_date": "2024-03-31",
  "status": "at_risk",
  "created_at": "2024-01-01T00:00:00Z"
}
```

### Update Key Result

**Endpoint:** `PATCH /key-results/[id]`

**Authorization:** Admin, Team Lead, Employee (assigned user)

**Request Body:**
```json
{
  "current_value": 2.8,
  "status": "on_track"
}
```

**Response:** `200 OK`

## Check-Ins

### List Check-Ins

**Endpoint:** `GET /checkins`

**Authorization:** All roles

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "key_result_id": "uuid",
    "user_id": "uuid",
    "value": 75,
    "notes": "Made good progress this week",
    "created_at": "2024-01-20T15:30:00Z"
  }
]
```

### Submit Check-In

**Endpoint:** `POST /checkins`

**Authorization:** All roles

**Request Body:**
```json
{
  "key_result_id": "uuid",
  "value": 80,
  "notes": "Completed feature implementation"
}
```

**Response:** `201 Created`

### Get Pending Check-Ins

**Endpoint:** `GET /checkins/pending`

**Authorization:** All roles

**Response:** `200 OK`
```json
[
  {
    "key_result_id": "uuid",
    "title": "Reduce API response time",
    "last_checkin": "2024-01-15T10:00:00Z",
    "days_since": 5
  }
]
```

### Get Key Result Check-Ins

**Endpoint:** `GET /key-results/[id]/check-ins`

**Authorization:** All roles (if accessible)

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "user": {
      "id": "uuid",
      "name": "John Doe"
    },
    "value": 75,
    "notes": "Progress update",
    "created_at": "2024-01-20T15:30:00Z"
  }
]
```

## Comments

### Get Key Result Comments

**Endpoint:** `GET /key-results/[id]/comments`

**Authorization:** All roles (if accessible)

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "content": "Great progress this week!",
    "author": {
      "id": "uuid",
      "name": "Jane Smith"
    },
    "created_at": "2024-01-20T16:45:00Z"
  }
]
```

### Add Comment

**Endpoint:** `POST /key-results/[id]/comments`

**Authorization:** All roles (if accessible)

**Request Body:**
```json
{
  "content": "This looks promising, keep it up!"
}
```

**Response:** `201 Created`

## Notifications

### Get Notifications

**Endpoint:** `GET /notifications`

**Authorization:** All roles

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "title": "New Comment",
    "message": "Jane Smith commented on your key result",
    "type": "comment",
    "read": false,
    "created_at": "2024-01-20T17:00:00Z"
  }
]
```

### Mark Notification as Read

**Endpoint:** `PATCH /notifications/[id]`

**Authorization:** All roles (own notifications)

**Request Body:**
```json
{
  "read": true
}
```

**Response:** `200 OK`

### Create Notification

**Endpoint:** `POST /notifications`

**Authorization:** Admin, Team Lead

**Request Body:**
```json
{
  "title": "Check-In Reminder",
  "message": "Please submit your weekly check-in",
  "type": "reminder",
  "target": {
    "type": "user",
    "ids": ["uuid1", "uuid2"]
  }
}
```

**Response:** `201 Created`

## Dashboard

### Admin Dashboard

**Endpoint:** `GET /dashboard/admin/[organization_id]`

**Authorization:** Admin only

**Response:** `200 OK`
```json
{
  "totalTeams": 5,
  "activeOkrs": 23,
  "avgCompletion": 68,
  "atRiskOkrs": 4
}
```

### Team Lead Dashboard

**Endpoint:** `GET /dashboard/team-lead/[team_id]`

**Authorization:** Team Lead only

**Response:** `200 OK`
```json
{
  "team_name": "Engineering",
  "total_members": 12,
  "active_objectives": 4,
  "avg_progress": 72,
  "at_risk_count": 1
}
```

### Employee Dashboard

**Endpoint:** `GET /dashboard/employee`

**Authorization:** Employee only

**Response:** `200 OK`
```json
{
  "assigned_key_results": 3,
  "pending_checkins": 1,
  "avg_progress": 65,
  "upcoming_deadlines": 2
}
```

## Users

### List Users

**Endpoint:** `GET /users`

**Authorization:** Admin only

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "employee",
    "team_id": "uuid",
    "last_login": "2024-01-20T09:00:00Z"
  }
]
```

### Get Inactive Users

**Endpoint:** `GET /users/inactive`

**Authorization:** Admin only

**Response:** `200 OK`
```json
[
  {
    "id": "uuid",
    "name": "Jane Doe",
    "last_login": "2024-01-05T10:30:00Z"
  }
]
```

## Error Responses

All endpoints may return the following error responses:

**401 Unauthorized**
```json
{
  "error": "Invalid or missing token"
}
```

**403 Forbidden**
```json
{
  "error": "You do not have permission to access this resource"
}
```

**404 Not Found**
```json
{
  "error": "Resource not found"
}
```

**400 Bad Request**
```json
{
  "error": "Validation error: title is required"
}
```

**500 Internal Server Error**
```json
{
  "error": "An unexpected error occurred"
}
```

## Rate Limiting

Currently, no rate limiting is implemented. For production deployments, consider implementing rate limiting at the API gateway or application level to prevent abuse.

## Versioning

The current API is version 1 and does not include versioning in the URL path. Future versions will use URL versioning (e.g., `/api/v2/objectives`).
