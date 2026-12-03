---
title: Composer
description: Nutzung von Composer in deiner Produktivumgebung.
---

Wenn du Composer direkt auf der Kommandozeile verwendest, nutze im Produktivbetrieb immer diese Optionen:

- `--optimize-autoloader` erstellt eine Klassenzuordnung, damit Composer PHP-Klassen ohne Suche im Dateisystem findet.
  Das reduziert den Aufwand beim Laden der Klassen bei jeder Anfrage. Details findest du in der
  [Composer-Dokumentation](https://getcomposer.org/doc/articles/autoloader-optimization.md).
- `--no-dev` überspringt Entwicklungsabhängigkeiten aus `require-dev` und schließt die Regeln aus `autoload-dev` aus.
  So bleiben unnötige Entwicklungswerkzeuge aus deiner produktiven Installation fern.
- `--prefer-dist` bevorzugt Paketarchive gegenüber Quellcode-Checkouts und beschleunigt so die Installation.
  Der Contao Manager setzt dafür die entsprechende Konfiguration `preferred-install: dist`.

Der Contao Manager wendet diese Optionen automatisch an. Hier sind einige Beispiele:

Um die in der `composer.lock` gespeicherten Versionen zu installieren:

```bash
composer install --optimize-autoloader --no-dev --prefer-dist
```

Verwende dieselben Optionen beim Aktualisieren aller Abhängigkeiten:

```bash
composer update --optimize-autoloader --no-dev --prefer-dist
```

Auch beim Installieren oder Deinstallieren eines Pakets:

```bash
# Erweiterung hinzufügen
composer require vendor/package --optimize-autoloader --no-dev --prefer-dist

# Erweiterung entfernen
composer remove vendor/package --optimize-autoloader --no-dev --prefer-dist
```

Um nur den Autoloader neu aufzubauen, verwende `--optimize` statt `--optimize-autoloader`:

```bash
composer dump-autoload --no-dev --optimize
```

{{% notice "note" %}}
Auf deinem Produktivserver ist Composer wahrscheinlich nicht global verfügbar. Du kannst stattdessen
[`composer.phar` manuell herunterladen](https://getcomposer.org/download/latest-stable/composer.phar) und beispielsweise
im Home-Verzeichnis deines Benutzers ablegen. Anschliessend kannst du Composer über `php ~/composer.phar` ausführen.
{{% /notice %}}

{{% notice "warning" %}}
Achte darauf, für die `composer`-Befehle die richtige PHP-Version zu verwenden. Falls die global verfügbare `php`-Version
nicht mit der PHP-Version deiner Website übereinstimmt, musst du das passende PHP-Binary manuell angeben, z. B.:

```bash
/usr/bin/php8.5 ~/composer.phar update --optimize-autoloader --no-dev --prefer-dist
```
{{% /notice %}}

{{% notice "tip" %}}
Wenn du den Contao Manager ohnehin verwendest, kannst du Composer auch über `contao-manager.phar.php` aufrufen, statt
Composer separat herunterzuladen. Führe beispielsweise den folgenden Befehl im Installationsverzeichnis deiner
Contao-Instanz aus, um alle Pakete zu aktualisieren:

```bash
/usr/bin/php8.5 public/contao-manager.phar.php composer update --optimize-autoloader --no-dev --prefer-dist
```
{{% /notice %}}
