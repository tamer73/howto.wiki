<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# 

---

# Funktionsbeschreibung: CIP (Check IP) Skript

## Überblick

Das CIP-Skript ist ein leistungsstarkes Bash-Tool zur Analyse und Verwaltung von IP-Adressen in UFW-Firewall-Logs. Es bietet umfassende Informationen zu einzelnen IP-Adressen oder IP-Bereichen und ermöglicht die Überprüfung von Reputationsdaten über die AbuseIPDB-API.

## Hauptfunktionen

### 1. Einzelne IP-Adresse analysieren

```bash
cip 195.211.190.102
```

- Zeigt detaillierte UFW-Log-Informationen
- Liefert WHOIS-Daten
- Prüft den UFW-Blockierungsstatus
- Führt eine Reputationsprüfung über AbuseIPDB durch
- Zeigt GeoIP-Informationen (falls verfügbar)


### 2. IP-Muster suchen (Wildcard-Suche)

```bash
cip 195.211*
```

- Findet alle IP-Adressen, die dem angegebenen Muster entsprechen
- Zeigt die Anzahl der Einträge pro IP-Adresse
- Gibt den Blockierungsstatus jeder IP an
- Zeigt den Abuse-Score für jede IP


### 3. IP-Adressen blockieren

```bash
cip 195.211*-block
```

- Blockiert alle IP-Adressen, die dem angegebenen Muster entsprechen
- Fordert eine Bestätigung über whiptail an
- Fügt UFW-Regeln für jede IP-Adresse hinzu


## Zusätzliche Funktionen

### IP-Reputationsprüfung

Das Skript integriert die AbuseIPDB-API zur Überprüfung der Reputation einer IP-Adresse:

- Abuse-Score
- Gesamtzahl der Berichte
- Länder- und ISP-Informationen
- Letzte Berichte mit Kommentaren


### Automatische Rechteverwaltung

- Erkennt, wenn es ohne Root-Rechte ausgeführt wird
- Führt sich selbst mit sudo aus, wenn erforderlich


### Benutzerfreundliche Ausgabe

- Farbcodierte Ausgabe mit ccze
- Übersichtliche Formatierung
- Hilfreiche Optionen und Beispiele bei Aufruf ohne Parameter


## Voraussetzungen

- UFW (Uncomplicated Firewall)
- jq (für JSON-Verarbeitung)
- ccze (für farbige Ausgabe)
- whiptail (für interaktive Dialoge, optional)
- geoiplookup (für GeoIP-Informationen, optional)


## Verwendung

```bash
cip [OPTION] IP_ADRESSE
```


### Optionen

- `--help`, `-h`: Zeigt die Hilfe an
- `IP_ADRESSE`: Eine spezifische IP-Adresse zur Analyse
- `IP_MUSTER*`: Ein Muster zur Suche nach mehreren IP-Adressen
- `IP_MUSTER*-block`: Blockiert alle IP-Adressen, die dem Muster entsprechen

<div style="text-align: center">⁂</div>

[^1]: https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/29954073/de0aca1c-91db-46b7-987c-520af20a32b5/paste.txt

