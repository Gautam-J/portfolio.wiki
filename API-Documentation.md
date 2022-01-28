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

## AWS
```json
POST /api/upload
{
    "file": "image.png/.svg"
}
```

## Education

### Degree
```json
GET /api/education/degree
[
    {
        "institution": "Name of the institution",
        "degree": "Name of the degree",
        "startDate": "yyyy-mm-dd",
        "endDate": "yyyy-mm-dd",
    }
]

POST /api/education/degree/new
{
    "institution": "Name of the institution",
    "degree": "Name of the degree",
    "startDate": "yyyy-mm-dd",
    "endDate": "yyyy-mm-dd",
}
```

### Certification
```json
GET /api/education/certification
[
    {
        "name": "Name of the certification",
        "organization": "Name of the organization",
        "issueDate": "yyyy-mm-dd",
        "credential": "linkToCredential.com"
    }
]

POST /api/education/certification/new
{
    "name": "Name of the certification",
    "organization": "Name of the organization",
    "issueDate": "yyyy-mm-dd",
    "credential": "linkToCredential.com"
}
```

## Experience
```json
GET /api/experience
[
    {
        "_id": "Name of the company",
        "minStartDate": "yyyy-mm-dd",
        "maxEndDate": "yyyy-mm-dd",
        "onGoing": "boolean"
        "positions": [
            "pos1",
            "pos2",
        ]
    }
]

POST /api/experience/new
{
    "company": "Name of the company",
    "position": "Position",
    "startDate": "yyyy-mm-dd"
}

PATCH /api/experience/update
{
    "company": "Name of the company",
    "position": "Position whose end date needs to be updated",
    "endDate": "yyyy-mm-dd"
}
```

## Intro
```json
GET /api/intro
[
    {
        "role": "Name of the role"
    }
]

POST /api/intro
{
    "role": "Name of the role"
}
```

## Project
```json
GET /api/project
[
    {
        "title": "Title of the project",
        "date": "yyyy-mm-dd",
        "link": "linkToProject.com",
        "imageURL": "imageOfProject.png"
    }
]

POST /api/project/new
{
    "title": "Title of the project",
    "date": "yyyy-mm-dd",
    "link": "linkToProject.com",
    "imageURL": "imageOfProject.png"
}
```

## Technology
GET /api/technology
```json
[
    {
        "_id": "language",
        "technologies": [
            "lang1",
            "lang2",
        ]
    },
    {
        "_id": "framework",
        "technologies": [
            "framework1",
            "framework2",
        ]
    },
    {
        "_id": "others",
        "technologies": [
            "other1",
            "other2",
        ]
    }
]

POST /api/technology/new
{
    "name": "nameOfTechnology",
    "type": "others | language | framework"
}
```