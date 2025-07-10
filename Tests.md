# Testfälle

<html>
<body>
<!--StartFragment--><html><head></head><body>
Name des Tests | Alle Parameter | Erwartetes Resultat
-- | -- | --
testFollow_success | follower (User), followedId (Long) | Neuer Follow-Eintrag wird erstellt
testFollow_selfFollow_notAllowed | follower = User(1), followedId = 1 | Kein Follow, Rückgabe: Optional.empty()
testFollow_alreadyExists | Follow existiert bereits | Kein Duplikat, Rückgabe: Optional.empty()
testUnfollow_success | follower (User), followedId (Long) | Follow-Eintrag wird gelöscht, Rückgabe: true
testUnfollow_notExisting | follower (User), followedId (Long) | Kein Eintrag vorhanden, Rückgabe: false
testFollow_followedUserNotFound | follower (User), invalid ID | Rückgabe: Optional.empty()

</body></html><!--EndFragment-->
</body>
</html>