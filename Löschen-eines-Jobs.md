Um einen Job zu löschen müssen alle Beziehungen im Datenschema bekannt sein, das Schema ist im folgenden zu sehen:

[[https://github.com/Fenox/LSC1ProgrammingTool/blob/Refactoringv0.2/DatenbankSchema.jpg|alt=Datenbankschema]]

## Löschen von Einträgen:
Ein eintrag kann aus einer Tabelle gelöscht werden wenn der Primärschlüssel in keiner Tabelle vorkommt, zu der eine Beziehung besteht. Bestehen keine Beziehungen über den Primärschlüssel kann ein Eintrag auch nicht gelöscht werden (siehe tworkdata, TurnTable)

### Beispiel: Löschen aus tjobname
Ein Eintrag aus tjobname kann gelöscht werden, wenn in den Tabellen zu denen eine Beziehung besteht der Primärschlüssel des zu löschenden Jobs nicht vorkommt. In diesem Fall wären die Spalten JobT1, JobT2 in twt und JobNr in tjobdata zu überprüfen.