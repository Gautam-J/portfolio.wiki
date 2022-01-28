# API Documentation

> NOTE: Although the database gets updated in real time, since Next.js uses server side rendering, it caches the previously fetched data. Thus, in order to view the updated data, rebuild the website.

**All routes are protected by an API Key taken from the header `x-auth-token`.**

## About

```json
GET /api/about
{
    "description": "Sample description"
}

POST /api/about/new
{
    "description": "Sample description"
}
```
