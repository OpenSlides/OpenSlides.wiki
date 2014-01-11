Konzeptvorschlag von Norman, Stand 11/2012 (siehe auch [http://piratepad.net/Ohh1RBp1lt](http://piratepad.net/Ohh1RBp1lt))

## Person

Ausgangspunkt ist ein Personenobjekt, das von OpenSlides verwaltet wird. Das Personenobjekt hat folgende wesentliche Funktionen und Eigenschaften:

* Personenobjekte werden über Apps (z. B. eine Teilnehmer-App von OpenSlides) oder Schnittstellen zu anderen Anwendungen (z. B. LDAP) an OpenSlides angebunden.

* Seine Attribute können bei OpenSlides angezeigt werden
  +  auf einer Folie (Slide),
  +  als Einzelansicht (View),
  +  als Überblicksansicht (Overview).

* Ein Mensch kann sich mit diesem Objekt zugeordneten Daten bei OpenSlides authentifizieren und so Daten sehen und verwalten. Er kann auch bestimmte, nur sein Personenobjekt betreffende Daten sehen und verwalten.

* Das Objekt wird von den verschiedenen Apps verarbeitet und für deren Funktionalität verwendet (z. B. Antragstellung).

Für den ersten Punkt ist zu klären, ob OpenSlides stets oder für jede Anbindung unterschiedlich einen Schreibzugriff auf den Datenbestand ermöglicht.
Für den zweiten Punkt sind vielfältige Attribute denkbar.

* Zu klären ist, welche Attribute ein Personenobjekt mindestens haben muss.
* Zu klären ist, ob weitere Attribute abgeschlossen sind oder frei definiert werden können
* Zu klären ist, ob und wie über bestimmte Attribute (etwa Konfigurationsattribute) die Anzeige für unterschiedliche Personen unterschiedlich eingestellt werden kann.

Für den dritten Punkt ist zu klären, ob die Authentifizierung für alle Personen gilt oder durch Pflichtattribute eingestellt werden soll. Ferner ist zu klären, wie der authentifizierte Benutzer in OpenSlides tätig werden kann. Die entsprechenden Attribute (Benutzerberechtigungen (i. e. S.) sind zu sichten.

Für den vierten Punkt ist zu klären, ob und wie die Apps den Personen Attribute hinzufügen können und ob und wie es voreingestellte Werte gibt. Ferner ist zu klären, ob und wie die Funktionalität für verschiedene Personen verschieden eingestellt werden kann.

Unabhängig von den Personenobjekten ist die Benutzung von OpenSlides durch einen anonymen Benutzer einzuordnen.

### Ergänzungen
* **Vertretungsfrage**: Keine Verwendung eines manipulierten Request.users. Der Request.user ist immer der angemeldete tatsächliche Benutzer. Es gibt jedoch für Formulare ein VertretungsField bei welchem aus allen vertretbaren Personen ausgewählt werden kann. Ist diese keine, wird nichts angezeigt. Auch natürliche Personen können vertreten werden. (Gründe: Die App soll entscheiden können, ob jemand auch als Vertreter agieren darf oder nicht; z.B. nicht beim Formular Passwort ändern.)

## Teilnehmerapp

OpenSlides bietet mindestens eine App, die Personenobjekte anbindet. Der Datenbestand wird unmittelbar in der OpenSlides-Datenbank verwaltet.

> Frage: Soll die App deaktivierbar sein?

Die Teilnehmerapp bietet zwei Typen von Personenobjekten, nämlich ein Objekt, das einen einzelnen Menschen repräsentiert (User), und ein Objekt, das mehrere Menschen repräsentiert (Group).

### Teilnehmer (User)
> Frage: Handelt es sich bei diesem Typ um einen Teilnehmer i. e. S. oder einen Benutzer?

### Gruppe (Group)
> Frage: Repräsentiert die Gruppe ausschließlich einzelne Menschen oder soll sie auch Strukturen repräsentieren können, m. a. W. können Gruppen Mitglieder von Gruppen sein?


## Andere Apps

### Anträge
Die Antragsapp bietet die Möglichkeit, Personen als Antragsteller und Unterstützer einzusetzen.
Sollen weitere Bezüge hergestellt werden (z. B. Zuordnung der Meinung bestimmter Personen zu einem Antrag, etwa bei namentlicher Abstimmung)? 

### Ämter und Wahlen
Die App für Ämter und Wahlen bietet die Möglichkeit bestimmte Personen für ein Wahlamt kandidieren und wählen zu lassen.

Sollen weitere Bezüge hergestellt werden (z. B. Zuordnung der Meinung bestimmter Personen zu einem Antrag, etwa bei namentlicher Wahl oder Aufnahme von Vorschlagenden oder Unterstützern)?



# Gespräch am 11.01.2014

Das person Objekt soll mindestens folgende Attribute haben. Weitere Attribute sind erlaubt:

* ID (Eindeutig über alle Persons)
* full_name
* short_name
* sort_criterion
* data (Dictonary mit weiteren Informationen zu dem Benutzer)
* has_permission(PERMISSON_STRING)

