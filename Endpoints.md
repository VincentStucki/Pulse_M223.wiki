# 🚀 Endpoints
| Endpunkt-URL                                  | HTTP-Methode | Beschreibung                                                          | Benötigte Daten                                              |
|-----------------------------------------------|--------------|-----------------------------------------------------------------------|--------------------------------------------------------------|
| `/auth/signup`                                | POST         | Registriert einen neuen Benutzer                                      | Body: `email`, `password`                                    |
| `/auth/signin`                                | POST         | Authentifiziert einen bestehenden Benutzer                             | Body: `email`, `password`                                    |
| `/api/users/{id}`                             | GET          | Gibt das Profil eines Benutzers zurück                                | Pfad-Parameter: `id`                                         |
| `/api/users/{id}/media`                       | GET          | Listet alle Medien eines bestimmten Benutzers auf                     | Pfad-Parameter: `id`                                         |
| `/api/media`                                  | POST         | Erstellt ein neues Medium für den eingeloggten Benutzer               | Header: `Authorization: Bearer <JWT>`<br>Body: `type`, `content` |
| `/api/media/{id}`                             | GET          | Gibt ein einzelnes Medium zurück                                      | Pfad-Parameter: `id`                                         |
| `/api/media/{id}`                             | PUT          | Aktualisiert ein Medium (nur Ersteller)                               | Header: `Authorization: Bearer <JWT>`<br>Pfad-Parameter: `id`<br>Body: `type`, `content` |
| `/api/media/{id}`                             | DELETE       | Löscht ein Medium (nur Ersteller)                                     | Header: `Authorization: Bearer <JWT>`<br>Pfad-Parameter: `id` |
| `/api/me`                                     | GET          | Liefert das aktuell eingeloggte Benutzer-Profil                       | Header: `Authorization: Bearer <JWT>`                        |
| `/api/follow/{followedId}`                    | POST         | Folgt einem anderen Benutzer                                          | Header: `Authorization: Bearer <JWT>`<br>Pfad-Parameter: `followedId` |
| `/api/follow/{followedId}`                    | DELETE       | Entfolgt einem Benutzer                                               | Header: `Authorization: Bearer <JWT>`<br>Pfad-Parameter: `followedId` |
| `/api/follow/users/{id}/followers`            | GET          | Listet alle Follower eines bestimmten Benutzers                        | Pfad-Parameter: `id`                                         |
| `/api/follow/users/{id}/following`            | GET          | Listet alle Benutzer, denen ein bestimmter User folgt                  | Pfad-Parameter: `id`                                         |
| `/api/reactions/media/{mediaId}`              | POST         | Erstellt eine Reaktion (Like/Kommentar) auf ein Media                  | Header: `Authorization: Bearer <JWT>`<br>Pfad-Parameter: `mediaId`<br>Body: `type`, `content` |
| `/api/reactions/{reactionId}/reply`           | POST         | Erstellt eine Antwort (Threaded Comment) auf eine existierende Reaktion | Header: `Authorization: Bearer <JWT>`<br>Pfad-Parameter: `reactionId`<br>Body: `type`, `content` |
| `/api/reactions/{id}`                         | GET          | Gibt die Details einer einzelnen Reaktion zurück                      | Pfad-Parameter: `id`                                         |

---

## 📂 Inhalt

- [🔐 Authentifizierung](#🔐-authentifizierung)
  - [POST `/auth/signup`](#post-authsignup)
  - [POST `/auth/signin`](#post-authsignin)
- [👤 User](#👤-user)
  - [GET `/api/users/{id}`](#get-apiusersid)
  - [GET `/api/users/{id}/media`](#get-apiusersidmedia)
- [📝 Media](#📝-media)
  - [POST `/api/media`](#post-apimedia)
  - [GET `/api/media/{id}`](#get-apimediacid)
  - [PUT `/api/media/{id}`](#put-apimediacid)
  - [DELETE `/api/media/{id}`](#delete-apimediacid)
- [👤 Me](#👤-me)
  - [GET `/api/me`](#get-apime)
- [🤝 Follow API](#🤝-follow-api)
  - [1. POST `/api/follow/{followedId}`](#1-post-apifollowfollowedid)
  - [2. DELETE `/api/follow/{followedId}`](#2-delete-apifollowfollowedid)
  - [3. GET `/api/follow/users/{id}/followers`](#3-get-apifollowusersidfollowers)
  - [4. GET `/api/follow/users/{id}/following`](#4-get-apifollowusersidfollowing)
- [💬 Reaction API](#💬-reaction-api)
  - [1. POST `/api/reactions/media/{mediaId}`](#1-post-apireactionsmediamediaid)
  - [2. POST `/api/reactions/{reactionId}/reply`](#2-post-apireactionsreactionidreply)
  - [3. GET `/api/reactions/{id}`](#3-get-apireactionsid)

---

## 🔐 Authentifizierung

### POST `/auth/signup`  
Registriert einen neuen Benutzer.

#### Request Body

```json
{
  "email": "test@example.com",
  "password": "securepassword"
}
```

#### Response

```json
{
  "id": 1,
  "email": "test@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
}
```

---

### POST `/auth/signin`  
Authentifiziert einen bestehenden Benutzer.

#### Request Body

```json
{
  "email": "test@example.com",
  "password": "securepassword"
}
```

#### Response

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6...",
  "expiresIn": 3600000
}
```

---

## 👤 User

### GET `/api/users/{id}`  
Gibt das Profil eines Benutzers zurück.

#### Pfad-Parameter

| Name | Typ  | Beschreibung                   |
|------|------|--------------------------------|
| id   | Long | ID des abzurufenden Benutzers  |

#### Response

```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

---

### GET `/api/users/{id}/media`  
Listet alle Medien eines Benutzers.

#### Pfad-Parameter

| Name | Typ  | Beschreibung                   |
|------|------|--------------------------------|
| id   | Long | ID des Benutzers               |

#### Response

```json
[
  {
    "id": 5,
    "type": "post",
    "content": "Hello World!",
    "creator": {
      "id": 1,
      "name": "Alice",
      "email": "alice@example.com"
    }
  }
]
```

---

## 📝 Media  
> 🔐 Authentifizierung erforderlich (JWT)

### POST `/api/media`  
Erstellt ein neues Medium für den eingeloggten Benutzer.

#### Header

```
Authorization: Bearer <JWT>
```

#### Request Body

```json
{
  "type": "post",
  "content": "This is my new post"
}
```

#### Response (200 OK)

```json
{
  "id": 10,
  "type": "post",
  "content": "This is my new post",
  "creator": {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com"
  }
}
```

---

### GET `/api/media/{id}`  
Gibt ein einzelnes Medium zurück.

#### Pfad-Parameter

| Name | Typ  | Beschreibung              |
|------|------|---------------------------|
| id   | Long | ID des Mediums            |

#### Response (200 OK)

```json
{
  "id": 5,
  "type": "post",
  "content": "Hello World!",
  "creator": { ... }
}
```

---

### PUT `/api/media/{id}`  
Aktualisiert ein Medium (nur vom Ersteller erlaubt).

#### Header

```
Authorization: Bearer <JWT>
```

#### Request Body

```json
{
  "type": "post",
  "content": "Updated content"
}
```

#### Response

| Statuscode      | Bedeutung                                     |
|-----------------|-----------------------------------------------|
| `200 OK`        | Medium erfolgreich aktualisiert               |
| `403 Forbidden` | Nicht erlaubt (nicht der Ersteller)           |
| `404 Not Found` | Medium nicht gefunden                         |

---

### DELETE `/api/media/{id}`  
Löscht ein Medium (nur vom Ersteller erlaubt).

#### Header

```
Authorization: Bearer <JWT>
```

#### Response

| Statuscode       | Bedeutung                           |
|------------------|-------------------------------------|
| `204 No Content` | Erfolgreich gelöscht                |
| `403 Forbidden`  | Nicht erlaubt (nicht der Ersteller) |
| `404 Not Found`  | Medium nicht gefunden               |

---

## 👤 Me

### GET `/api/me`  
Gibt die Informationen des aktuell eingeloggten Benutzers zurück.

#### Header

```
Authorization: Bearer <JWT>
```

#### Response

```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

---

## 🤝 Follow API

### 1. POST `/api/follow/{followedId}`  
Fügt eine neue Follow-Beziehung hinzu.

#### Pfad-Parameter

| Name         | Typ   | Beschreibung                          |
|--------------|-------|---------------------------------------|
| followedId   | Long  | ID des Benutzers, dem gefolgt wird    |

#### Response

| Statuscode        | Bedeutung                                       |
|-------------------|-------------------------------------------------|
| `200 OK`          | Erfolgreich gefolgt                             |
| `400 Bad Request` | Existiert nicht oder bereits gefolgt            |

---

### 2. DELETE `/api/follow/{followedId}`  
Löscht eine bestehende Follow-Beziehung.

#### Pfad-Parameter

| Name         | Typ   | Beschreibung                         |
|--------------|-------|--------------------------------------|
| followedId   | Long  | ID des Benutzers, der entfolgt wird  |

#### Response

| Statuscode        | Bedeutung                              |
|-------------------|----------------------------------------|
| `204 No Content`  | Erfolgreich entfolgt                   |
| `400 Bad Request` | Nicht gefunden oder ungültig           |

---

### 3. GET `/api/follow/users/{id}/followers`  
Gibt alle Benutzer zurück, die dem Benutzer mit der angegebenen ID folgen.

#### Pfad-Parameter

| Name | Typ  | Beschreibung                   |
|------|------|--------------------------------|
| id   | Long | ID des Benutzers               |

#### Response (200 OK)

```json
["alice", "bob", "carla"]
```

---

### 4. GET `/api/follow/users/{id}/following`  
Gibt alle Benutzer zurück, denen der Benutzer mit der angegebenen ID folgt.

#### Pfad-Parameter

| Name | Typ  | Beschreibung                   |
|------|------|--------------------------------|
| id   | Long | ID des Benutzers               |

#### Response (200 OK)

```json
["janet", "marco", "kevin"]
```

---

## 💬 Reaction API

### 1. POST `/api/reactions/media/{mediaId}`  
Erstellt eine neue Reaktion (z. B. Kommentar oder Like) auf ein Media.

#### Pfad-Parameter

| Name     | Typ   | Beschreibung                                                   |
|----------|-------|----------------------------------------------------------------|
| mediaId  | Long  | Die ID des Media-Objekts, das kommentiert oder geliked wird    |

#### Request Body

```json
{
  "type": "comment",
  "content": "Tolles Bild!"
}
```

#### Response (200 OK)

```json
{
  "id": 12,
  "type": "comment",
  "content": "Tolles Bild!",
  "authorName": "vincent"
}
```

| Statuscode        | Bedeutung                             |
|-------------------|----------------------------------------|
| `200 OK`          | Reaktion wurde erfolgreich erstellt     |
| `400 Bad Request` | Media existiert nicht oder ungültig     |

---

### 2. POST `/api/reactions/{reactionId}/reply`  
Antwortet auf eine bestehende Reaktion (z. B. verschachtelte Kommentare).

#### Pfad-Parameter

| Name        | Typ   | Beschreibung                                     |
|-------------|-------|--------------------------------------------------|
| reactionId  | Long  | Die ID der Reaktion, auf die geantwortet wird    |

#### Request Body

```json
{
  "type": "comment",
  "content": "Ich stimme dir zu!"
}
```

#### Response (200 OK)

```json
{
  "id": 13,
  "type": "comment",
  "content": "Ich stimme dir zu!",
  "authorName": "vincent"
}
```

| Statuscode        | Bedeutung                              |
|-------------------|-----------------------------------------|
| `200 OK`          | Antwort erfolgreich gespeichert          |
| `400 Bad Request` | Ungültige Parent Reaction                |

---

### 3. GET `/api/reactions/{id}`  
Gibt die Details einer einzelnen Reaktion zurück.

#### Pfad-Parameter

| Name | Typ   | Beschreibung                       |
|------|-------|------------------------------------|
| id   | Long  | Die ID der Reaktion, die geladen wird |

#### Response (200 OK)

```json
{
  "id": 13,
  "type": "comment",
  "content": "Ich stimme dir zu!",
  "authorName": "vincent"
}
```

| Statuscode      | Bedeutung                    |
|-----------------|------------------------------|
| `200 OK`        | Reaktion erfolgreich gefunden |
| `404 Not Found` | Keine Reaktion gefunden      |

---

### ℹ️ Hinweise

- `type` kann z. B. `"comment"` oder `"like"` sein.
- Alle Endpunkte, die den eingeloggten Benutzer benötigen, erwarten den JWT im Header:  
  ```
  Authorization: Bearer <dein-token>
  ```
- DTOs (z. B. `ReactionDto`) verhindern LazyInitializationExceptions beim Serialisieren.
- Verschachtelte Replies können durch rekursive DTO-Felder ergänzt werden.
