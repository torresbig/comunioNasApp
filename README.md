# ⚽ Comunio NAS App

Die eigenständige Java-Anwendung zur automatisierten Datensammlung, Verarbeitung und Aktualisierung für das Comunio-Projekt.

Dieses Repository enthält das bisherige Maven-/Eclipse-Projekt `nasApp` aus dem Repository [comunioFanApp](https://github.com/torresbig/comunioFanApp). Es wird auf der NAS ausgeführt und stellt die aufbereiteten Daten für die weiteren Comunio-Projektteile bereit.

## 🔗 Projektverbund

| Projekt | Aufgabe |
| --- | --- |
| [Comunio NAS App](https://github.com/torresbig/comunioNasApp) | Java-Anwendung für automatisierte Datenabfragen und Datenaktualisierung |
| [Comunio Fan App](https://github.com/torresbig/comunioFanApp) | Zentrale Datenablage im Verzeichnis `data/` |
| [Comunio Website](https://github.com/torresbig/comunioWebsite) | Weboberfläche zur Darstellung und Auswertung der Daten |

### Datenfluss

```text
Comunio NAS App (Java / Maven)
          │
          │ sammelt und verarbeitet Daten
          ▼
Comunio Fan App Repository
          │
          └── data/
                │
                ▼
          Comunio Website
```

**Wichtig:** Das Verzeichnis `data/` bleibt im Repository `comunioFanApp`. Die Website liest ihre JSON-Daten weiterhin von dort. Die Trennung dieses Repositories ändert daran nichts.

## 🧰 Technologien

- Java
- Maven
- Eclipse
- JSON-basierte Datenspeicherung
- Externe Fußball-, Statistik- und Comunio-Datenquellen

## 🚀 Projekt bauen

Voraussetzung ist eine installierte Java-Version passend zur Maven-Konfiguration sowie Maven.

Im Projektstammverzeichnis ausführen:

```bash
mvn clean package
```

Das ausführbare JAR inklusive der benötigten Abhängigkeiten wird gemäß der bestehenden Maven-Konfiguration erzeugt. Der konfigurierte Main-Class-Einstiegspunkt lautet `comunio.nas.dataScraper.comunio.ComunioDataUpdater`:

```text
target/comunioNas.jar
```

Diese JAR kann anschließend auf die NAS übertragen und dort gestartet werden.

## 💻 Entwicklung mit Eclipse

Das Repository enthält die Eclipse-Projektdateien sowie die Maven-Konfiguration. Zum Import in Eclipse:

1. Repository klonen.
2. In Eclipse **File → Import → Existing Maven Projects** wählen.
3. Das geklonte Projektverzeichnis auswählen.
4. Maven-Projekt importieren und Abhängigkeiten aktualisieren.

## 📁 Projektstruktur

```text
comunioNasApp/
├── .github/                 # Projektbezogene Agent-/Hilfsdateien
├── .settings/               # Eclipse-Einstellungen
├── src/
│   ├── main/java/           # Java-Anwendung
│   └── test/java/           # Tests
├── org/                     # Mitgeführte jsoup-Quellbestandteile
├── pom.xml                  # Maven-Konfiguration
├── .classpath               # Eclipse-Klassenpfad
├── .project                 # Eclipse-Projektdefinition
└── .gitignore
```

## 🔄 Zusammenspiel mit den anderen Repositories

- Änderungen an der Java-Anwendung werden ausschließlich hier versioniert.
- Die von der NAS-Anwendung erzeugten bzw. aktualisierten Datendateien bleiben im Verzeichnis `data/` des Repositories [comunioFanApp](https://github.com/torresbig/comunioFanApp).
- Die Website [comunioWebsite](https://github.com/torresbig/comunioWebsite) verwendet weiterhin die bestehenden Daten-URLs aus `comunioFanApp`.

## ⚠️ Hinweise

- Dies ist ein privates Fan- und Analyseprojekt und steht in keiner offiziellen Verbindung zu Comunio.
- Zugangsdaten, API-Tokens und andere Geheimnisse gehören nicht in das Repository.
- Die bisherige NAS-Build-Konfiguration wird übernommen. Änderungen an Deployment oder NAS-Pfaden sind nicht Bestandteil dieser Repository-Trennung.

---

**Comunio NAS App** – die Datenverarbeitung hinter Comunio Ultra. ⚽
