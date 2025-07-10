# JUnit-Tests

## Media
Name des Tests | Alle Parameter | Erwartetes Resultat
-- | -- | --
testSaveMedia_success | Media, User | Media wird gespeichert mit gesetztem Creator
testFindById_exists | mediaId | Gibt Optional<Media> zurück
testFindById_notFound | ungültige mediaId | Gibt Optional.empty() zurück
testDeleteMedia_success | mediaId, User (Creator) | Media wird gelöscht, Rückgabe: true
testDeleteMedia_wrongUser | mediaId, User (nicht Creator) | Rückgabe: false, Media wird nicht gelöscht
testUpdateMedia_success | mediaId, updatedMedia, User (Creator) | Felder werden aktualisiert und gespeichert
testUpdateMedia_wrongUser | mediaId, updatedMedia, User (nicht Creator) | Rückgabe: Optional.empty(), keine Änderung
testUpdateMedia_notFound | ungültige mediaId | Rückgabe: Optional.empty()
testFindByUserId_success | userId | Gibt Liste aller Medien zurück, die zu diesem User gehören

---

## Follow
Name des Tests | Alle Parameter | Erwartetes Resultat
-- | -- | --
testFollow_success | follower (User), followedId (Long) | Neuer Follow-Eintrag wird erstellt
testFollow_selfFollow_notAllowed | follower = User(1), followedId = 1 | Kein Follow, Rückgabe: Optional.empty()
testFollow_alreadyExists | Follow existiert bereits | Kein Duplikat, Rückgabe: Optional.empty()
testUnfollow_success | follower (User), followedId (Long) | Follow-Eintrag wird gelöscht, Rückgabe: true
testUnfollow_notExisting | follower (User), followedId (Long) | Kein Eintrag vorhanden, Rückgabe: false
testFollow_followedUserNotFound | follower (User), invalid ID | Rückgabe: Optional.empty()

---
## Reaction
Name des Tests | Alle Parameter | Erwartetes Resultat
-- | -- | --
testCreateReaction_success | mediaId (Long), Reaction, User | Reaktion wird erfolgreich gespeichert
testCreateReaction_mediaNotFound | ungültige mediaId, Reaction, User | Rückgabe: Optional.empty()
testReplyToReaction_success | parentId, reply-Objekt, User | Antwort wird gespeichert und parent sowie media korrekt gesetzt
testReplyToReaction_notFound | ungültige parentId, Reaction, User | Rückgabe: Optional.empty()
testFindById_existingReaction | gültige reactionId | Gibt Optional<Reaction> zurück
testFindById_notFound | ungültige reactionId | Gibt Optional.empty() zurück

---

# Integrationstest
Phase | Inhalt
-- | --
Given | Eine Testdatenbank mit leerem mediaRepository, ein gespeicherter User
When | Ein POST-Request an /api/media mit gültigem JSON wird ausgeführt
Then | Das Media-Objekt wird gespeichert und kann über das Repository gefunden werden

# End-To-End Test
<img width="211" alt="image" src="https://github.com/user-attachments/assets/bb1223ce-69b2-4302-9043-d044bcbd2c89" />
<img width="209" alt="image" src="https://github.com/user-attachments/assets/b99d2a1c-c51b-4a6a-97d5-e2268ae29213" />




