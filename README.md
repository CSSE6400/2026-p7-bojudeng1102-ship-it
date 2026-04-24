# CSSE6400 Week 7 Practical

This project implements asynchronous task processing for TaskOverflow using Celery.

## Features

- Redis-based worker queue for local development
- SQS-based broker support
- Asynchronous iCal calendar generation for todo items
- Task status and result retrieval endpoints

## API Endpoints

### Create calendar generation task
`POST /api/v1/todos/ical`

Creates an asynchronous task to generate an iCal calendar from todo items.

### Check task status
`GET /api/v1/todos/ical/<task_id>/status`

Returns the current status of the calendar generation task.

### Get task result
`GET /api/v1/todos/ical/<task_id>/result`

Returns the generated iCal calendar content if the task has completed.

## Local Development

### Install dependencies
This project uses Poetry.

### Run with Docker Compose
```bash
docker compose up --build