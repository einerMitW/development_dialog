# Development Dialog
Software sollte Probleme lösen, intuitiv und leicht für den Anwender zu verstehen sein und dabei die Triade der Softwareentwicklung hochhalten: Modularität, Testbarkeit/Dokumentation und Skalierbarkeit.

Die folgenden Schritte sind ein Dialog des Entwicklers mit der Software.

Ziele des Dokuments sind:
- Nutzerzentrierte Entwicklung
- Fokus auf MVP und Kernfunktionen
- Festlegen der Grundzüge und Abwägung der Technologien
- Eingrenzen des Scopes: Was will ich, was will ich nicht?
- Iterative Entwicklung auf Grundlage eines MVP
  Für die einzelnen Entwicklungsschritte stellt man sich Fragen, um seine Ziele und Strategie dorthin genauer kennenzulernen. Es geht um einen inneren Dialog mit dem Produkt.
## Begriffslexikon

## Ist-Analyse
Wie werden Prozesse bisher behandelt?
Was sind vorhandene Tools oder Software?
Welche Welche Probleme gibt es damit?
Wer nutzt das Aktuelle Software?
Wo fängt die Software an wo hört sie auf?

## 1) Anforderungen
Was für ein Problem löst meine Anwendung?
Für wen ist meine Anwendung?
Warum mache ich das Projekt?
Usecases: Als Anwender will ich ... tun, um ... Ziele zu erreichen:
Abuse Case und Evil User Behavior:

## 2) Datenmodell
Was sind meine Datenentitäten und welche Attribute haben sie?
Wie werden diese Daten erhoben?
Wie werde ich die Daten anwenden / abrufen?
Wie interagieren die Daten untereinander?

## 3) MVP Idee
Ist das Feature wirklich eine Kernfunktion?
Folgende Features nach der Erstimplementierung / Deployment

## 4) User Interaktion Design
- Welche Screens werden benötigt?

## 5) Skala
- Sollen echte Nutzer auf die Anwendung?
- Wie viele Anwender sollen es werden?
- Ist es eine Studien-, Hobby-, Portfolio-Anwendung?
- Verwende ich es in 1, 6, 12 Monaten noch?

## 6) High Level Architektur
- Welche generellen Container hat das System (Frontend, Backend, DB, ...)? (Am besten in einem C4-Modell)
- Wie sieht die Kommunikation zwischen diesen Teilen aus (Wer muss mit wem verbunden werden)?
- Welches sind die kritischen Bestandteile meiner Architektur, ohne die die Applikation gar nicht läuft?
----
**Bis hierhin waren alle Überlegungen nicht technisch.**
----
## 7) Sicherheit
- Welche Angriffsvektoren gibt es nach STRIDE?
- Least Privilege: Hat jede Komponente wirklich nur die minimal notwendigen Rechte auf die Daten?
- Unvertrauenswürdigkeit: Wie behandelt das System Eingaben, die zwar syntaktisch korrekt, aber semantisch bösartig sind?

## 8) Datenminimierung & Rollenvergabe
- Welche Daten müssen User von sich preisgeben?
- Kann ich diese Daten minimieren oder pseudonymisieren?
- Sind diese Daten personenbezogen und wie gehe ich damit um?
- Wie kann ich das "Recht auf Vergessenwerden" auf den technischen Komponenten umsetzen?

- Welche Rollen gibt es?
- Wie werden diese Rollen an User vergeben?
- Wie werden User Identifiziert?
- Wie werden User Authentifiziert?
- Wie stellt man sicher, dass die Rollenvergabe kein Single Point of Failure wird? 

## 9) Stack
- Welche Tools kann ich für die einzelnen Container der Architektur verwenden (kurz begründet)?
- Wie arbeiten die einzelnen Tools zusammen (Technisch konkrete Kommunikation)?
- Wie kann ich die Anwendung deployen? --> Deployment Path 

  **Nach der Festlegung der Anwendungsfälle, Funktionen, Skala, Navigation, Datenminimierung, Datenschutz und der generellen Architektur kann man nun in die Entwicklung einsteigen**
## 10) Einstieg in die Entwicklung
1. Anlegen der Ordnerstruktur
2. Festlegen von Entwicklungsmaximen: Sprache, Commit- und Branch-Conventions, KISS, Clean Code, ...
   - Siehe [[DevelopingRules]]
1. Aufsetzen der Datenstruktur. Dabei die in 6. bestimmten kritischsten Elemente zuerst!
2. Aufsetzen eines User Story Backlogs mit Kanban-Board zum Projektmanagement (Epics, User Stories, Tasks, Bug / Refactoring Report)

## 11) Iterative Weiterentwicklung
Ab der Implementierung des MVP und dessen Deployment können weitere Features hinzugefügt werden, die in 4. gestrichen wurden.
### Integrationsworkflows
- Test driven Development
- 