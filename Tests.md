# Testfälle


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

