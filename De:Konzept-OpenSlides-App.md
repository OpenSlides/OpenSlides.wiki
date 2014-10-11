* Voraussetzung: REST-API
* unterstützte Plattformen: iOS und Android
* plattformunabhängiges Framework (z.B. cordova.apache.org, kivy.org), d.h. templates mit jquery-mobile

Inhaltlich:
* hauptsächlich nur view-templates (KEIN: Verwaltungsfunktionen, Config, Projektorsteuerbuttons, Chat, Dashboad/Widgets!)
* Menü:
 * Projektor (erst klein, bei Klick auf Vollbild)
 * Tagesordnung (Übersicht, ItemDetailView mit Rednerliste + Button 'setze mich auf RL')
 * Anträge (Übersicht, MotionDetailView, ggf. Ergebnis auf extra "Seite")
 * Wahlen (Übersicht, AssignmentDetailView + Button 'selbst kandidieren bzw. vorschlagen', ggf. Ergebnis auf extra "Seite")
 * Teilnehmer (Übersicht, DetailView)
 * Dateien (Übersicht)
* Allgemein: PDF-Generierung, Filter pro Übersichtsseite, Volltextsuche
* optional: eigene Profil/Passwort bearbeiten; about-Seite mit Versionsnummer