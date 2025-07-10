# Endpoints


---

# 🚀 Endpoints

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


## 🔐 AUTHENTIFIZIERUNG (`/auth`)

### POST `/auth/signup`
Registriert einen neuen Benutzer.

**Body**
```json
{
  "email": "test@example.com",
  "password": "securepassword"
}
```

**Response**
```json
{
  "id": 1,
  "email": "test@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
}
```

---

### POST `/auth/signin`
Authentifiziert den Benutzer.

**Body**
```json
{
  "email": "test@example.com",
  "password": "securepassword"
}
```

**Response**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6...",
  "expiresIn": 3600000
}
```

---

## 👤 USER (`/api/users`)

### GET `/api/users/{id}`
Gibt das Profil eines Benutzers zurück.

**Response**
```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

### GET `/api/users/{id}/media`
Listet alle Medien eines Benutzers auf.

**Response**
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

## 📝 MEDIA (`/api/media`)

> 🔐 Authentifizierung erforderlich (JWT)

### POST `/api/media`
Erstellt ein neues Medium für den eingeloggten Benutzer.

**Header**
```
Authorization: Bearer <JWT>
```

**Body**
```json
{
  "type": "post",
  "content": "This is my new post"
}
```

### GET `/api/media/{id}`
Gibt ein einzelnes Medium zurück.

### PUT `/api/media/{id}`
Aktualisiert ein Medium (nur vom Ersteller erlaubt).

### DELETE `/api/media/{id}`
Löscht ein Medium (nur vom Ersteller erlaubt).

---

## 👤 GET `/api/me`

Gibt die Informationen des aktuell eingeloggten Users zurück.

**Header**
```
Authorization: Bearer <JWT>
```

**Response**
```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

---

## ℹ️ Hinweis
- JWT Token muss in der Header-Zeile `Authorization` gesendet werden:
  ```
  Authorization: Bearer <dein_token>
  ```
---

## Follow API

### 1. Folge einem Benutzer

**POST** `/api/follow/{followedId}`  
Fügt eine neue Follow-Beziehung hinzu.

#### Pfad-Parameter

| Name        | Typ   | Beschreibung                         |
|-------------|--------|-------------------------------------|
| `followedId` | `Long` | ID des Benutzers, dem gefolgt wird |

#### Antworten

| Statuscode        | Bedeutung                                       |
|-------------------|-------------------------------------------------|
| `200 OK`          | Erfolgreich gefolgt                              |
| `400 Bad Request` | Existiert nicht oder bereits gefolgt            |

#### Beispiel


---

### 2. Entfolge einen Benutzer

**DELETE** `/api/follow/{followedId}`  
Löscht eine bestehende Follow-Beziehung.

#### Antworten

| Statuscode        | Bedeutung                              |
|-------------------|----------------------------------------|
| `204 No Content`  | Erfolgreich entfolgt                   |
| `400 Bad Request` | Nicht gefunden oder ungültig           |

---

### 3. Liste der Follower eines Benutzers

**GET** `/api/follow/users/{id}/followers`

#### Antwort

```json
["alice", "bob", "carla"]

---

### 4. Liste der Benutzer, denen ein Benutzer folgt

**GET** `/api/follow/users/{id}/following`

#### Antwort

```json
["janet", "marco", "kevin"]

---

## 💬 Reaction API

### 1. Reaktion auf ein Media erstellen

**POST** `/api/reactions/media/{mediaId}`  
Erstellt eine neue Reaktion (z. B. Kommentar oder Like) auf ein Media.

#### 🔹 Pfad-Parameter

| Name     | Typ  | Beschreibung                                                   |
|----------|------|----------------------------------------------------------------|
| `mediaId`  | Long | Die ID des Media-Objekts, das kommentiert oder geliked wird   |

#### 🔹 Request Body Beispiel

```json
{
  "type": "comment",
  "content": "Tolles Bild!"
}
```

#### 🔹 Antwort Beispiel

```json
{
  "id": 12,
  "type": "comment",
  "content": "Tolles Bild!",
  "authorName": "vincent"
}
```

#### 🔹 Mögliche Statuscodes

| Statuscode        | Bedeutung                             |
|-------------------|----------------------------------------|
| `200 OK`          | Reaktion wurde erfolgreich erstellt     |
| `400 Bad Request` | Media existiert nicht oder ungültig     |

---

### 2. Antwort auf eine Reaktion erstellen

**POST** `/api/reactions/{reactionId}/reply`  
Antwortet auf eine bestehende Reaktion (z. B. ein verschachtelter Kommentar).

#### 🔹 Pfad-Parameter

| Name        | Typ  | Beschreibung                                     |
|-------------|------|--------------------------------------------------|
| `reactionId` | Long | Die ID der Reaktion, auf die geantwortet wird   |

#### 🔹 Request Body Beispiel

```json
{
  "type": "comment",
  "content": "Ich stimme dir zu!"
}
```

#### 🔹 Antwort Beispiel

```json
{
  "id": 13,
  "type": "comment",
  "content": "Ich stimme dir zu!",
  "authorName": "vincent"
}
```

#### 🔹 Mögliche Statuscodes

| Statuscode        | Bedeutung                              |
|-------------------|-----------------------------------------|
| `200 OK`          | Antwort erfolgreich gespeichert          |
| `400 Bad Request` | Ungültige Parent Reaction                |

---

### 3. Details zu einer Reaktion holen

**GET** `/api/reactions/{id}`  
Gibt die Details einer einzelnen Reaktion zurück.

#### 🔹 Pfad-Parameter

| Name | Typ  | Beschreibung                       |
|------|------|------------------------------------|
| `id` | Long | Die ID der Reaktion, die geladen werden soll |

#### 🔹 Antwort Beispiel

```json
{
  "id": 13,
  "type": "comment",
  "content": "Ich stimme dir zu!",
  "authorName": "vincent"
}
```

#### 🔹 Mögliche Statuscodes

| Statuscode      | Bedeutung                    |
|-----------------|------------------------------|
| `200 OK`        | Reaktion erfolgreich gefunden |
| `404 Not Found` | Keine Reaktion mit dieser ID gefunden |

---

### ℹ️ Hinweise

- `type` kann z. B. `"comment"` oder `"like"` sein.
- Alle Reaktionen werden automatisch mit dem eingeloggten Benutzer (`@AuthenticationPrincipal`) verknüpft.
- Durch Verwendung eines `ReactionDto` vermeidest du LazyLoading-Probleme beim Serialisieren.
- Wenn du verschachtelte Reaktionen (Replies von Replies) brauchst, kann `ReactionDto` rekursiv erweitert werden.




