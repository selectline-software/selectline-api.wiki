# Swagger in der SelectLine API nutzen

## Was ist Swagger?
Swagger ist eine Open-Source Werkzeugsammlung, um HTTP-Webservices zu erstellen, zu dokumentieren und zu nutzen. In der mit der SelectLine API mitgelieferten Installation, dient Swagger als Test- und Dokumentationsumgebung.

## Wo finde ich Swagger in der SelectLine API?
### Demo-Installation
Um sich einen Überblick zu verschaffen, kann die Demo genutzt werden. Für Tests ist die eigene Installation vorzuziehen, die dann in der zugehörigen Version vorliegt.
https://demo.slmobile.de/demoApi/swagger/ui/index#/

### Eigene Installation
Mit jeder Installation der API wird auch die zu dieser Version zugehörige Hilfe inkl. Swagger installiert.
* Wenn Sie den Link zur Hilfeseite nicht kennen, öffnen Sie den Mobile Manager --> Seite Webseite die Hilfe aufrufen - "...api/help".

![Mobile Manager](https://user-images.githubusercontent.com/31447000/112790428-99b4fc00-905f-11eb-8e32-c459972e0a04.png)
* Unter Grundlagen - Swagger wählen --> "Swagger-Dokumentation und Testumgebung" auswählen.


## Wie benutze ich Swagger?
Fasst alle Funktionen der API erfordern eine Anmeldung / einen gültigen Token. Wenn Sie bereits in Ihrer Anwendung eine Anmeldung implementiert haben und einen gültigen Token zurückerhalten, können Sie diesen für Testzwecke auch direkt in Swagger einsetzen und brauchen sich hier nicht erneut anmelden.
* Um sich per Swagger anzumelden, wählen Sie "Account", öffnen dann "POST/Login" und klicken oben rechts auf "Try it out".
![Account Login](https://user-images.githubusercontent.com/31447000/112790748-53ac6800-9060-11eb-957b-2df0a94b8e3d.png)
*  Daten in der Benutzeranmeldung eingeben ("Appkey" entfernen, wenn nicht vorhanden) --> Excecute.
* Wenn erfolgreich "AccessToken" aus dem Response kopieren, nach ganz oben scrollen --> "Authorize" klicken und Token einfügen --> "Authorize" klicken.
![Authorize](https://user-images.githubusercontent.com/31447000/112791013-e3eaad00-9060-11eb-8334-30fbfeb67ec9.png)

## Erste Abfrage
Abfragen können in der Regel direkt durchgeführt werden und liefern somit die ersten Ergebnisse. Wichtig zu wissen ist, dass beim Abfragen mehrerer Datensätze immer nur die ersten 10 zurückgegeben werden, wenn keine Anzahl definiert wurde.
* Wählen Sie "Article" --> "GET/Articles" öffnen und oben rechts "Try it out" klicken.
* Wenn gewünscht, Filtereinträge setzen --> "Execute" klicken.
* Im Response ist das Ergebnis zu lesen.