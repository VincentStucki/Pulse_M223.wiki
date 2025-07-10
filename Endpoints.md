# Endpoints


---

## 📂 Inhalt

- [Follow API](#follow-api)
  - [1. Folge einem Benutzer](#1-folge-einem-benutzer)
  - [2. Entfolge einen Benutzer](#2-entfolge-einen-benutzer)
  - [3. Liste der Follower eines Benutzers](#3-liste-der-follower-eines-benutzers)
  - [4. Liste der Benutzer, denen ein Benutzer folgt](#4-liste-der-benutzer-denen-ein-benutzer-folgt)
- [Reaction API](#reaction-api)
  - [1. Reaktion auf ein Media erstellen](#1-reaktion-auf-ein-media-erstellen)
  - [2. Antwort auf eine Reaktion erstellen](#2-antwort-auf-eine-reaktion-erstellen)
  - [3. Details zu einer Reaktion holen](#3-details-zu-einer-reaktion-holen)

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




