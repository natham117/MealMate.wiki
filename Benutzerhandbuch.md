Benutzerhandbuch.jpg

# Navigationsbar
**Beschreibung:**
Für die Clientseitige Navigation wurde der Angular Router implementiert.
In der app.config.ts wird der Router über provideRouter(routes) bereitgestellt, wobei die Routen in app.routes.ts definiert sind.
Die Anwendung verwendet routerLink-Direktiven zur Navigation zwischen den Komponenten und ein <router-outlet> zur dynamischen Anzeige der aktiven Seite.

**Funktionsweise:**
Beim Klick auf ein Navigationselement wird die URL geändert, ohne die Seite neu zu laden.
Der Router rendert die entsprechende Komponente im <router-outlet>.
Die Navigation erfolgt vollständig clientseitig (Single Page Application).

**Ergebnis:**
Die Navigation zwischen den Seiten funktioniert fehlerfrei und ohne vollständiges Neuladen der Anwendung.
Der Router wurde erfolgreich konfiguriert und getestet.