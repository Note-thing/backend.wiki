# Introduction

Cette page répertorie tous les endpoints disponibles via l'API avec des exemples de ce qu'elles prennent en paramètre, ainsi que ce qu'elles renvoient

# Code de retour (les plus fréquents)
- 403 : Problème d'authentification (manque le header token et / ou utilisateur invalide / inexistant)
- 422 : Problème de données (body de la requête invalide)
- 2xx : OK

# Format des erreurs
Afin de simplifier le traitement des erreurs pour l'utilisateur, toutes les erreures possèdent le **même format** qui est le suivant : 
```
{
    "messages": [
        "Password confirmation doesn't match Password",
        "Email has already been taken",
        "Password is too short (minimum is 6 characters)"
    ],
    "code": "bad_request"
}

```
- `messages` est un tableau contenant 1 ou plusieurs mesages d'erreurs.
- `code` est un short du type d'erreur. 
- le message de réponse http dépend du type d'erreur.

La ligne exhaustive d'erreur est : 
| Erreur                            | Code                 | Status http |
|-----------------------------------|----------------------|-------------|
| Bad Request                       | bad_request          | 400         |
| Credentials invalides             | invalid_credentials  | 403         |
| Information invalide              | invalid_information  | 400         |
| Token JWT invalide                | invalid_token        | 403         |
| Token JWT manquant                | missing_token        | 403         |
| Secret JWT manquant (voir config) | no_jwt_secret        | 403         |
| Not found                         | not_found            | 404         |
| Entité non-processable            | unprocessable_entity | 422         |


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
```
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
```
## GET /api/v1/notes/unlock/:id
Aucune réponse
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
### Requête
```
{
    "folder_id": "1"
}
```
### Réponse
```
{
    "folder_id": 1,
    "read_only": false,
    "lock": false,
    "id": 2,
    "reference_note": 1,
    "updated_at": "2022-01-26T20:05:43.000Z",
    "title": "Other",
    "body": "contenu",
    "created_at": "2022-01-25T17:00:27.000Z",
    "has_mirror": true,
    "tags": []
}
```
## GET / DELETE /api/v1/shared_notes/:id
### Réponse
#### GET
```
{
    "folder_id": 1,
    "read_only": false,
    "lock": false,
    "id": 2,
    "reference_note": 1,
    "updated_at": "2022-01-26T20:05:43.000Z",
    "title": "Other",
    "body": "contenu",
    "created_at": "2022-01-25T17:00:27.000Z",
    "has_mirror": true,
    "tags": []
}
```
#### DELETE
```
{
    "message": "shared note deleted"
}
```

## POST /api/v1/shared_notes
### Requête
{
    "note_id": "1",
    "sharing_type": "mirror"
}
### Réponse
```
{
    "folder_id": 1,
    "read_only": false,
    "lock": false,
    "id": 2,
    "reference_note": 1,
    "updated_at": "2022-01-26T20:05:43.000Z",
    "title": "Other",
    "body": "contenu",
    "created_at": "2022-01-25T17:00:27.000Z",
    "has_mirror": true,
    "tags": []
}
```
## POST /api/v1/signin
### Requête
```
{
    "email": "aaa@aaa.aa"
    "password": "pass$w0rd"
}
```

### Réponse
```
{
    "user":
    {
        "id":1,
        "email":"aaa@aa.aa",
        "created_at":"2022-01-25T16:50:10.000Z",
        "updated_at":"2022-01-25T16:51:55.000Z",
        "firstname":"John",
        "lastname":"Smith",
        "email_validated":true},
        "token":"3Pv8hukH7q3WV5tB94Z5ya03DzFLDL04D65CfexnW0f2E10JKTow6J8OLRTg66D7a14ADzXYcUU7nt0V1DE22OWJXU0VwbIjM67B93c7t"
}
```

## POST /api/v1/signup
### Requête
```
{
    "email": "aaa@aa.aa",
    "password": "Pa$$w0rd",
    "password_confirmation": "Pa$$w0rd",
    "firstname": "John"
    "lastname": "Smith"
}
```
### Réponse
```
{
    "user":
    {
        "id":1,
        "email":"aaa@aa.aa",
        "created_at":"2022-01-25T16:50:10.000Z",
        "updated_at":"2022-01-25T16:51:55.000Z",
        "firstname":"John",
        "lastname":"Smith",
        "email_validated":true},
        "token":"3Pv8hukH7q3WV5tB94Z5ya03DzFLDL04D65CfexnW0f2E10JKTow6J8OLRTg66D7a14ADzXYcUU7nt0V1DE22OWJXU0VwbIjM67B93c7t"
}
```

## POST /api/v1/password/forgot
### Requête
```
{
    "email": "aaa@aa.aa"
}
```
### Réponse
```
{
    status: "mail sent"
}
```

## POST /api/v1/pasword/reset
### Requête
```
{
    "password_token": "token",
    "password": "newPa$$w0rd"
}
```
### Réponse
```
{
    status: "resetted"
}
```
## PATCH /api/v1/users
### Requête
```
{
    "firstname": "Julien",
    "lastname": "Montandon",
    "email": "bbb@bb.bb"
}
```
### Réponse
```
{
    "user":
    {
        "id":1,
        "email":"bbb@bb.bb",
        "created_at":"2022-01-25T16:50:10.000Z",
        "updated_at":"2022-01-25T16:51:55.000Z",
        "firstname":"Julien",
        "lastname":"Montandon",
        "email_validated":true},
        "token":"3Pv8hukH7q3WV5tB94Z5ya03DzFLDL04D65CfexnW0f2E10JKTow6J8OLRTg66D7a14ADzXYcUU7nt0V1DE22OWJXU0VwbIjM67B93c7t"
}
```

## POST /api/v1/users/validate
### Requête
```
{
    "token": "3Pv8hukH7q3WV5tB94Z5ya03DzFLDL04D65CfexnW0f2E10JKTow6J8OLRTg66D7a14ADzXYcUU7nt0V1DE22OWJXU0VwbIjM67B93c7t"
}
```
