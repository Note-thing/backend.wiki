# Introduction

Cette page répertorie tous les endpoints disponibles via l'API avec des exemples de ce qu'elles prennent en paramètre, ainsi que ce qu'elles renvoient

# Liste des routes
## GET /api/v1/tags
### Réponse
```
[
    {
        "id": 25,
        "title": "TAG1",
        "created_at": "2022-01-26T19:54:20.000Z",
        "updated_at": "2022-01-26T19:54:20.000Z",
        "note_id": 2
    },
    {
        "id": 26,
        "title": "TAG2",
        "created_at": "2022-01-26T19:54:34.000Z",
        "updated_at": "2022-01-26T19:54:34.000Z",
        "note_id": 21
    }
]
```
## GET / POST / PUT / PATCH / DELETE /api/v1/tags/:id
### Requête
#### POST / PUT / PATCH
```
{
    "note_id": "1",
    "title": "titre"
}
``` 

#### 
### Réponse
#### GET / POST / PUT / PATCH
```
{
    "id": 25,
    "title": "TAG1",
    "created_at": "2022-01-26T19:54:20.000Z",
    "updated_at": "2022-01-26T19:54:20.000Z",
    "note_id": 2
}
```

#### DELETE
```
{
    "message": "tag deleted"
}
```

## TODO CHECK POST /api/v1/notes/tag

## GET / PUT / PATCH / DELETE /api/v1/notes/:id
### Requête
#### PUT / PATCH
```
{
    "title": "titre",
    "body": "contenu",
    "folder_id": "1"
}
```
### Réponse
#### GET / PUT / PATCH
```
{
    "folder_id": 1,
    "read_only": false,
    "lock": false,
    "id": 2,
    "reference_note": null,
    "updated_at": "2022-01-26T20:05:43.000Z",
    "title": "Other",
    "body": "# contenu",
    "created_at": "2022-01-25T17:00:27.000Z",
    "has_mirror": false,
    "tags": [
        {
            "id": 25,
            "title": "TAG1",
            "created_at": "2022-01-26T19:54:20.000Z",
            "updated_at": "2022-01-26T19:54:20.000Z",
            "note_id": 2
        }
    ]
}
```

#### DELETE
```
{
    "message": "Note deleted"
}
```

## POST /api/v1/notes
### Requête
```
{
    "title": "titre",
    "body": "contenu",
    "folder_id": "2"
}
```
### Réponse
{
    "folder_id": 1,
    "read_only": false,
    "lock": false,
    "id": 2,
    "reference_note": null,
    "updated_at": "2022-01-26T20:05:43.000Z",
    "title": "Other",
    "body": "contenu",
    "created_at": "2022-01-25T17:00:27.000Z",
    "has_mirror": false,
    "tags": []
}

## GET /api/v1/notes/unlock/:id

## GET /api/v1/notes/read_only/:id
### Réponse 
```
{
    "folder_id": 1,
    "read_only": false,
    "lock": true,
    "id": 2,
    "reference_note": null,
    "updated_at": "2022-01-26T20:05:43.000Z",
    "title": "Other",
    "body": "contenu",
    "created_at": "2022-01-25T17:00:27.000Z",
    "has_mirror": false,
    "tags": []
}
```
## PUT / PATCH / DELETE /api/v1/folders/:id
### Requête
#### PUT / PATCH
```
{
    "title": "titre"
}
```
### Réponse
#### PUT / PATCH
```
{
    "id": 12,
    "title": "titre",
    "created_at": "2022-01-26T20:15:12.000Z",
    "updated_at": "2022-01-26T20:15:12.000Z",
    "user_id": 1,
}
``` 

#### DELETE
```
{
    "message": "Folder deleted"
}
```
## POST /api/v1/folders
### Requête
```
{
    "message": "Folder deleted"
}
```

### Réponse
```
{
    "id": 12,
    "title": "titre",
    "created_at": "2022-01-26T20:15:12.000Z",
    "updated_at": "2022-01-26T20:15:12.000Z",
    "user_id": 1,
    "notes": []
}
```

## GET /api/v1/structure
### Réponse
```
[
    {
        "id": 1,
        "title": "Folder",
        "created_at": "2022-01-25T16:58:43.000Z",
        "updated_at": "2022-01-25T16:58:43.000Z",
        "user_id": 1,
        "notes": [
            {
                "id": 2,
                "title": "Other",
                "created_at": "2022-01-25T17:00:27.000Z",
                "updated_at": "2022-01-26T20:05:43.000Z",
                "folder_id": 1,
                "reference_note": null,
                "read_only": false,
                "lock": false,
                "has_mirror": false,
                "tags": [
                    {
                        "id": 25,
                        "title": "TAG1",
                        "created_at": "2022-01-26T19:54:20.000Z",
                        "updated_at": "2022-01-26T19:54:20.000Z",
                        "note_id": 2
                    }
                ]
            }
        ]
    },
    {
        "id": 4,
        "title": "IHM",
        "created_at": "2022-01-25T17:26:02.000Z",
        "updated_at": "2022-01-25T17:26:02.000Z",
        "user_id": 1,
        "notes": [
            {
                "id": 21,
                "title": "ASD",
                "created_at": "2022-01-26T19:54:29.000Z",
                "updated_at": "2022-01-26T19:54:29.000Z",
                "folder_id": 4,
                "reference_note": null,
                "read_only": false,
                "lock": false,
                "has_mirror": false,
                "tags": [
                    {
                        "id": 26,
                        "title": "TAG2",
                        "created_at": "2022-01-26T19:54:34.000Z",
                        "updated_at": "2022-01-26T19:54:34.000Z",
                        "note_id": 21
                    }
                ]
            }
        ]
    },
    {
        "id": 12,
        "title": "titre",
        "created_at": "2022-01-26T20:15:12.000Z",
        "updated_at": "2022-01-26T20:15:12.000Z",
        "user_id": 1,
        "notes": []
    }
]
```

## GET /api/v1/notes/:id/shared_notes
### Réponse
```
[
    {
        "id": 12,
        "title": "Other",
        "body": "# Other\n## oasd\n\nGuillaume la pute",
        "created_at": "2022-01-26T20:19:51.000Z",
        "updated_at": "2022-01-26T20:19:51.000Z",
        "note_id": 2,
        "uuid": "40b663d9-b4ca-4560-8a7c-c5709c15ea0c",
        "sharing_type": "copy_content"
    }
]
```
## POST /api/v1/shared_notes/:uuid/copy
## GET / DELETE /api/v1/shared_notes/:id
- POST /api/v1/shared_notes
- POST /api/v1/signin
- POST /api/v1/signup
- POST /api/v1/password/forgot
- POST /api/v1/pasword/reset
- PATCH /api/v1/users
- POST /api/v1/users/validate