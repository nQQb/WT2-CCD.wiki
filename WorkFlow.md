## Hier mal der Übliche Workflow
(es muss nicht danach gegangen werden, aber ich empfehle es für einen reibungslosen ablauf ohne größere Komplikationen)

### Windows User

Empfehlung: [Github Desktop](https://desktop.github.com/)

### Linux User

`$ yum install git-core` 
oder 
`$ sudo apt-get install git`

## Erstmalige Benutzung

Das Projekt _clonen_ damit man das Projekt local hat.

# Ablauf um ein neues feature einzubauen

- auf den branch **master** gehen und via _git pull_ die neuste version holen.
- einen neuen branch erstellen.
- auf den neuen branch arbeiten bis das feature fertig ist (kleine aufgaben mit einem kommentar commiten was getan wurde)
- **merge master into der _neue branch_** um den aktuellen master in deinen branch zu holen (falls es änderungen gab werden die nun angezeigt)
- ausbessern des aktuellen merge konflikt (falls es einen gab)
- den **_neuen branch_ ins master mergen**
- den aktuellen neuen master branch pushen
- done