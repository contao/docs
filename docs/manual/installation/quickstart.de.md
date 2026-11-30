---
title: "Contao Installieren – Quickstart"
description: "Die ersten Schritte zur Contao Installation mit dem Contao Manager."
url: "installation/quickstart"
aliases:
- /de/installation/quickstart/
weight: 15
---

Wir gehen hier davon aus, dass du entweder die aktuellste Version oder die
[Long Term Support Version](https://docs.contao.org/manual/de/installation/contao-aktualisieren/#long-term-support-versionen)
mit dem Contao Manager installieren willst. Das ist der einfachste und für Einsteiger empfohlene Weg.
Einige Hosting-Anbieter bieten 1-Klick-Installationen an. Für das beste Nutzungserlebnis empfehlen wir jedoch, 
bei der Installation von Contao den Contao Manager oder die Konsole zu verwenden.

Diese Anleitung führt dich Schritt für Schritt durch die Installation. Du brauchst keine technischen Vorkenntnisse. Sie
dauert etwa 15 Minuten. Die meiste Zeit arbeitet dein Server von allein.

Der [Contao Manager](../../installation/contao-manager/) ist ein kleines Programm, das in deinem Webbrowser läuft.
Er lädt Contao herunter, installiert es und richtet es mit wenigen Klicks ein.


## Was du brauchst

Stelle vor dem Start sicher, dass du diese drei Dinge hast. Dein Hosting-Anbieter stellt sie im Admin-Panel bereit.

- **Eine Domain mit HTTPS.** Die Domain ist deine Webadresse, zum Beispiel `example.com`. HTTPS bedeutet, dass die
  Verbindung zu deiner Website verschlüsselt ist. Du erkennst es am Schloss-Symbol im Browser. Ohne HTTPS zeigt der
  Contao Manager eine orange Leiste mit dem Text »!! Unsichere Verbindung !!«.
- **Ein Ordner `public` als Wurzelverzeichnis (Document Root) der Domain.** Das Wurzelverzeichnis ist der Ordner auf
  deinem Server, den die Domain den Besuchern zeigt. Bei Contao ist das immer der Ordner `public` in deinem
  Installationsordner. Beispiel: `example.com` zeigt auf `/www/example/public`. Das stellst du im Admin-Panel deines
  Hosting-Anbieters ein. Jede Contao-Installation braucht eine eigene Domain oder Subdomain.
- **Eine leere Datenbank.** Eine Datenbank ist der Ort, an dem Contao deine Seiten, Inhalte und Benutzer speichert.
  Contao braucht eine MySQL- oder MariaDB-Datenbank. Lege sie im Admin-Panel deines Hosting-Anbieters an und notiere
  die Zugangsdaten: Benutzername, Passwort, Server (oft `localhost`) und Name der Datenbank. Du brauchst sie in
  Schritt 14.

Außerdem brauchst du ein Programm, um Dateien auf deinen Server hochzuladen, ein FTP-Programm wie FileZilla oder
Cyberduck. FTP ist ein Weg, Dateien zwischen deinem Computer und deinem Server zu kopieren. Die Zugangsdaten dafür
bekommst du von deinem Hosting-Anbieter.

{{% notice note %}}
Der Contao Manager braucht PHP 8.1 oder neuer auf deinem Server. Hat dein Server eine ältere PHP-Version, lädt der
Contao Manager eine ältere Version von sich selbst herunter, die damit noch funktioniert. Dann fehlen die Funktionen
der neuesten Version, du kannst Contao aber trotzdem installieren und aktualisieren. Details findest du unter
[Systemvoraussetzungen](../../installation/contao-manager/#systemvoraussetzungen).
{{% /notice %}}


## Schritt für Schritt

### Contao Manager herunterladen und starten

1. Öffne [contao.org/de/download.html](https://contao.org/de/download.html) in deinem Browser und lade die Datei
   `contao-manager.phar.php` herunter. Benenne sie nicht um.
2. Öffne dein FTP-Programm und melde dich an deinem Server an.
3. Lade die Datei `contao-manager.phar.php` in den Ordner `public` deiner Installation hoch.
4. Rufe die Adresse `https://example.com/contao-manager.phar.php` in deinem Browser auf. Ersetze `example.com` durch
   deine Domain.
5. Warte einen Moment. Es erscheint die Meldung »Installing Contao Manager ...«. Die Datei lädt den neuesten Contao
   Manager herunter, ersetzt sich selbst damit und lädt die Seite neu. Du musst nichts tun.

   Danach siehst du die Seite **Willkommen** des Contao Managers.

### Konto für den Contao Manager anlegen

{{% notice info %}}
Dieses Konto gilt nur für den Contao Manager. Es ist **nicht** das Konto, mit dem du dich später im Contao-Backend
anmeldest.
{{% /notice %}}

6. Gib im Feld **Benutzername** einen Benutzernamen ein.
7. Klicke auf **Benutzerkonto erstellen**. Dein Gerät fragt dich jetzt, ob es einen Passkey anlegen soll. Ein Passkey ist eine
   Anmeldung ohne Passwort: Du bestätigst sie mit deinem Fingerabdruck, deinem Gesicht, der PIN deines Geräts oder
   deinem Passwortmanager.

   ![Die Seite Willkommen mit dem Feld Benutzername]({{% asset "images/manual/installation/de/welcomepage-contao-manager.png" %}}?classes=shadow)

   Möchtest du lieber ein Passwort, klicke stattdessen auf den Pfeil neben der Schaltfläche **Benutzerkonto erstellen**.

   ![Der Pfeil neben Benutzerkonto erstellen öffnet weitere Optionen]({{% asset "images/manual/installation/de/manager-account-options.png" %}}?classes=shadow)

   Klicke dann auf **Mit Passwort anmelden**, gib ein Passwort mit mindestens 8 Zeichen ein und klicke auf
   **Benutzerkonto erstellen**.

   ![Konto mit Passwort anlegen]({{% asset "images/manual/installation/de/manager-account-password.png" %}}?classes=shadow)

8. Die Seite **Zwei-Faktor Anmeldung** erscheint. Zwei-Faktor-Authentifizierung bedeutet, dass du neben deiner
   Anmeldung einen zweiten Nachweis brauchst, einen Code aus einer App auf deinem Handy. Sie schützt den Contao
   Manager besser.

   ![Zwei-Faktor-Authentifizierung]({{% asset "images/manual/installation/de/manager-two-factor.png" %}}?classes=shadow)

   Klicke auf **Zwei-Faktor-Anmeldung konfigurieren**, scanne den QR-Code mit einer Authenticator-App, gib den Code aus
   der App ein und klicke auf **Aktivieren**. Oder klicke auf **Zwei-Faktor-Anmeldung überspringen**. Der Contao Manager
   erinnert dich später daran.

### Server prüfen

9. Die **Systemprüfung** startet. Warte, bis alle Zeilen einen grünen Haken haben. Der Contao Manager prüft die
   PHP-Version, findet das PHP-Programm auf deinem Server und prüft, ob Composer funktioniert. Composer ist das
   Werkzeug, das Contao und seine Bestandteile herunterlädt.

   {{% notice note %}}
Standardmäßig nutzt der Contao Manager die Composer Resolver Cloud. Das ist ein Dienst der Contao Association, der
die aufwendigen Berechnungen für Composer übernimmt, damit auch Server mit wenig Arbeitsspeicher Contao installieren
können. Dabei werden deine Paketinformationen an diesen Dienst übermittelt. Mit der Schaltfläche **Ändern** kannst du
das ändern.
   {{% /notice %}}

   ![Die Systemprüfung]({{% asset "images/manual/installation/de/manager-system-check.png" %}}?classes=shadow)

   In der Zeile **Contao-Installation** steht »Es wurde keine Contao-Installation gefunden.« Das ist richtig so.
10. Klicke in dieser Zeile auf **Einrichtung**.
11. Klicke auf der Seite **Willkommen** auf **Los geht's**.
12. Die Seite **Webserver-Einrichtung** prüft deine Ordner. Du solltest »Die Verzeichnisstruktur auf deinem Server ist
    korrekt eingerichtet!« sehen. Klicke auf **Weiter**.

    ![Webserver-Einrichtung]({{% asset "images/manual/installation/de/manager-webserver-setup.png" %}}?classes=shadow)

    {{% notice warning %}}
Siehst du hier einen Fehler, zeigt dein Wurzelverzeichnis nicht auf den Ordner `public`. Korrigiere das im
Admin-Panel deines Hosting-Anbieters.
    {{% /notice %}}

### Contao installieren

13. Wähle auf der Seite **Contao-Installation** die Version. Bist du unsicher, lass **Contao 6.0 (Neuste)**
    ausgewählt. Wähle **Contao 5.7 (Langzeit-Support)**, wenn du eine Version mit längerer Unterstützung möchtest.
    Möchtest du eine fertige Beispiel-Website ansehen, setze den Haken bei **Beispiel-Webseite installieren**. Klicke
    dann auf **Installieren**.

    ![Die Contao-Version wählen]({{% asset "images/manual/installation/de/contao-manager-setup.png" %}}?classes=shadow)

    Ein **Hintergrund-Prozess** startet. Der Contao Manager lädt Contao herunter. Das dauert einige Minuten. Den Fortschritt
    siehst du im Fenster. Für alle Details klicke auf das Konsolen-Symbol
    ![Konsolenausgabe anzeigen/verstecken]({{% asset "icons/konsolenausgabe.png" %}}?classes=icon&lightbox=false).

    ![Die Installation läuft]({{% asset "images/manual/installation/de/contao-manager-background-task.png" %}}?classes=shadow)

    {{% notice warning %}}
Schließe den Browser nicht, solange der Hintergrund-Prozess läuft.
    {{% /notice %}}

### Datenbank verbinden

14. Die Seite **Datenbank-Verbindung** fragt nach den Zugangsdaten deiner Datenbank. Fülle diese Felder aus:
    **Benutzername**, **Passwort**, **Server (:Port)** und **Datenbankname**. Nutze die Daten, die du am Anfang notiert
    hast. Alternativ gibst du alles in einer Zeile im Feld **Datenbank-URL** ein. Klicke dann auf **Speichern**.

    ![Die Datenbankverbindung]({{% asset "images/manual/installation/de/manager-database.png" %}}?classes=shadow)

    Der Contao Manager speichert die Daten in der Datei `.env.local` in deinem Installationsordner. Du siehst
    »Erfolgreich verbunden«.
15. Der Contao Manager meldet jetzt »Es gibt N ausstehende Schema-Änderungen«. Das heißt: Die leere Datenbank braucht noch
    ihre Tabellen. Klicke auf **Datenbank prüfen**.
16. Du siehst die Liste der Änderungen. Klicke auf **Ausführen**. Wenn der Vorgang fertig ist, klicke auf
    **Bestätigen & Schließen**.

    ![Die Datenbankänderungen]({{% asset "images/manual/installation/de/manager-database-updates.png" %}}?classes=shadow)

    ![Die Datenbank ist auf dem neuesten Stand]({{% asset "images/manual/installation/de/manager-database-done.png" %}}?classes=shadow)

### Backend-Konto anlegen

{{% notice info %}}
Mit diesem Konto meldest du dich im Contao-Backend an, in dem du deine Website bearbeitest.
{{% /notice %}}

17. Fülle **Benutzername**, **Name**, **E-Mail-Adresse** und **Passwort** aus. Klicke dann auf **Konto hinzufügen**.

    ![Das Backend-Konto]({{% asset "images/manual/installation/de/manager-backend-account.png" %}}?classes=shadow)

### Fertig

18. Du siehst »Geschafft! Contao x.y.z wurde erfolgreich installiert.« Klicke auf **Contao Login**. Das öffnet das
    Contao-Backend unter `https://example.com/contao`. Melde dich mit dem Konto aus Schritt 17 an.

    ![Contao ist installiert]({{% asset "images/manual/installation/de/manager-installed.png" %}}?classes=shadow)

    Um später Erweiterungen und Updates zu verwalten, klicke stattdessen auf **Contao Manager starten** oder rufe
    `https://example.com/contao-manager.phar.php` erneut auf.

Als Nächstes kannst du [die erste Startseite anlegen](../../anleitungen/die-erste-startseite/).
