Ergebnisse aus einer Brainstorming-Sitzung zur Entwicklung eines Konzept von "OpenSlides 4", größtenteils Neustrukturierung des Backends.

# wiederkehrende Sitzungen
* OS - Manager
* Wöchentlich / Monatlich / etc.
* Templates aus dem Manager wiederherstellen
* mehrere Instanzen für wiederkehrende Veranstaltungen
* taggend History-(time)stamps
* ansprechen mehrerer DBs / alternativ DB über Fremdschlüssel erwalten
  * User-DB
  * Termin DB
  * ...
  * eine eigene DB Pro Gremium

[Schaubild zum Konzeptdiagram auf Draw.io](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=OS%204%20DB%20Konzeot.drawio#R7Vpdd5owGP41XG4HAli8rB%2Frdk677axdZ3uzk0GErJG4GCvs1y%2BYIB%2Bhas%2B0eGhvlPchCeR58n6YaNjDWXLB4Dy6ogEiBjCDxLBHBgB9zxKfGZBKwAWmBEKGAwlZBXCN%2FyIF5s2WOECLSkNOKeF4XgV9GsfI5xUMMkZX1WZTSqpPncMQacC1D4mO%2FsABjyQKTLPAPyIcRrx2YwbztgpYRDCgqxJkjw17yCjl8mqWDBHJqMtpkf0%2BPHF3814MxXyfDve3ZHq1Avf3o%2FHNp4fbgXf18PMdkKM8QrKsznfB05wBMYwgWxiDVYQ5up5DP7uzEnILLOIzIixLXMLFXCowxQkSTx2owRHjKHnyra0NF2IJITpDnKWiiergKPbSqrkqpMihqKRCjkElfrgZtyBIXCiOnsFXT2cnEMtFmZTxiIY0hmRcoANGl3GQ8TEyhVW0uaR0rpj7jThP1dqHS06rvKIE80nW%2FT1wlXlXujVK1NBrI82NWMx3Ujbu1kO4uVl0W1t5PznBbFbbFRMk0CXz0RaybOWukIWIb2nnNK8Ahgjk%2BLH6HgdX9OxN0cMr6rapqK3FtC8sFIDhDm4uP4uLieEK1Pz%2B7XKiiS8iFa9qteCMPqAhJZQJJKZxtgKmmJAaBAkOY2H6glUk8EEW97BIJOfqxgwHAXkqjFaX1AECp1cNnK4eOC27IXKCY0VOS08sB3Mjq%2BRDJZdqdqMDuoOzpzt4bbqDZW%2BNcGr1HkmL7VKcQETbV8J%2BqxI6LUp41hkNLbNNER0tLV3sCok76u0DZAmrV00TXsv1tauTBE6OJAu0zJKnsQS7W8jUfwL2dPLBSxYyfY38Xx0m362S32%2BZ%2FHxXqMS%2B32H2nd2B52Xp1%2BOzXpnEwXm275bRSOBigf2mgLw78euslGbtNsw6x%2FZO5%2BoJXykWD96QbpvNKTEfQZYjqlN5v602juNtH0eWK9o4a102k%2F4PqXoNUvVI5hhTun5PX619Af9ZZruQQhp7OjXNjIAC6oXZ903eWbyM7C%2Fx7jqfbdX1e%2B%2B27H1nrynv2%2B7J8a%2FXXR1O%2FfaZnRN%2BOgroxVeH07%2BjZaK2%2BQd6%2BdVQAJzQedHmOK6tn2r5DJ6Zhk3T95vS8Gjw%2BvJwzQv2PAI8ng%2B8nQEa%2B%2B%2FNgX2PjECrp4Dg7RjwKKK2ehAI9JPAW8RWkPBlHHY3YPZrKdDSA6b3ogFT3%2FmWB7LnRulQNtkcyq6Nujpt7%2Fk2pR2rqfY6XiWh771IGgdlGtMyjenp0dhwwHAoGoVZ%2FJtKbqMU%2F0izx%2F8A)

# Voting
* namentliches- und pseudo-anonymes Voting
  * Stimmen gewichten
  * User-ID Trackign
    * nicht sicher, es soll auch nicht anmaßen sicher zu sein
  * Weisung + Mandate / Verträter (später umzusetzen da extrem komplex)

# User Komfort
* persönliche Benachrichtigungen
* User-Label statt Tags
  * muss sortierbar und filterbar sein
  * Farbe, Tagname, uID
* User "Dashboard", alle Interaktionen mit OS in einer Seite darstellen

# Protokoll (Im Core statt als Plugin)
* mehrere Protokolle müssen angefertigt werden können
* Wählen, Agenda, Anträge, Nutzer, auswählen; sortieren und als
  * PDF-Exportieren
  * Vorschau in der UI anbieten
  * als XLSX exportieren