# Beschreibung der Projektidee
Die Webanwendung Pulse ist eine soziale Media App, in der Benutzer kurze Inhalte wie Posts, Reels und Shorts veröffentlichen können. Diese Medieninhalte sind jeweils einem Benutzer zugeordnet. Andere Benutzer können darauf reagieren, Kommentare hinterlassen und Likes vergeben. Die Reaktionen können zusätzlich eine Antwort auf andere Reaktionen sein, was eine mehrstufige Kommunikation ermöglicht. Das Ziel der App ist es, eine einfache, mobile-freundliche Plattform zum Teilen und Interagieren mit kreativen Inhalten zu schaffen.


Entität | Beschreibung
-- | --
User | Benutzer mit Name,   E-Mail, Profilbild usw.
Media | Ein Beitrag   (Post, Reel oder Short) mit Typ, Inhalt, Ersteller (User)
Reaction | Ein Kommentar oder   Like auf einen Media-Inhalt, mit Typ (Kommentar oder Like), Autor (User), optional   zugeordneter Media-Post oder anderer Reaktion
Follow | Beziehung   zwischen zwei Benutzern (follower → followed)

#	Beziehungen:
•	User 1:N Media (ein Benutzer hat viele Inhalte)
•	Media 1:N Reaction (ein Beitrag hat viele Reaktionen)
•	User 1:N Reaction (ein Benutzer kann viele Reaktionen machen)
•	Reaction 0:N Reaction (Reaktionen auf Reaktionen, z. B. Antworten)
•	User N:N User über die Follow-Tabelle


# Motivation
Ich habe mich für eine Media-App entschieden, weil ich selbst oft soziale Plattformen nutze und deren Aufbau spannend finde. Durch diese Projektidee kann ich nachvollziehen, wie die Kernfunktionen technisch umgesetzt werden. Ausserdem bietet die App viele Möglichkeiten zur Erweiterung, z. B. mit Hashtags, Benachrichtigungen oder Feed-Algorithmen. Der persönliche Nutzen liegt darin, dass ich mit dem Projekt eine praxisnahe Grundlage für spätere Webentwicklungen schaffe – sowohl technisch als auch konzeptionell.



