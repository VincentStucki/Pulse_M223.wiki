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
