<p align="center">
  <a href="#kitamatch-in-ihrer-stadt">
    <img src="documents/img/kitamatch-banner.png" alt="KitaMatch – Koordinierte Kitaplatzvergabe für Ihre Stadt. Kontaktieren Sie uns!" width="100%">
  </a>
</p>

# KitaMatch

[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-blue)](#lizenz)
[![Status: archiviert](https://img.shields.io/badge/Status-archiviert-lightgrey)](#für-entwicklerinnen-und-entwickler)
[![Publikation: JMID 2021](https://img.shields.io/badge/Publikation-JMID%202021-8a3ab9)](https://doi.org/10.22574/jmid.2021.12.003)

**Open-Source-Software für die schnelle, faire und transparente Vergabe von Kitaplätzen.** Im Einsatz in 11 Kommunen, u. a. in Kaiserslautern, Tübingen und im Kreis Steinfurt (Stand: Januar 2026).

Viele Eltern melden ihr Kind bei mehreren Kitas an. Dann halten manche Familien mehrere Zusagen, während andere monatelang warten. Mit KitaMatch vergeben alle Kitas und Kindertagespflegepersonen einer Kommune ihre Plätze in einem gemeinsamen Verfahren: Die Kitas machen Angebote, und die Antworten der Eltern ergeben sich automatisch aus ihrer Wunschliste. So hält jede Familie höchstens einen Platz, und frei werdende Plätze werden sofort weitervergeben.

> [!NOTE]
> Dieses Repository enthält den **archivierten Quellcode** von KitaMatch. Ansprechpartner für den Einsatz in Ihrer Kommune finden Sie unter [KitaMatch in Ihrer Stadt](#kitamatch-in-ihrer-stadt).

**[Für Jugendämter und Träger](#für-jugendämter-und-träger) · [Für Eltern](#für-eltern) · [So funktioniert die Vergabe](#so-funktioniert-die-vergabe) · [Wissenschaftliche Grundlage](#wissenschaftliche-grundlage) · [Dokumentation](#dokumentation) · [KitaMatch in Ihrer Stadt](#kitamatch-in-ihrer-stadt)**

---

## Für Jugendämter und Träger

- **Trägerübergreifend und freiwillig.** Kitas aller Träger und Kindertagespflegepersonen vergeben ihre Plätze gemeinsam. Die Trägerautonomie bleibt gewahrt: Jede Einrichtung entscheidet nach ihren eigenen Aufnahmekriterien, welchem Kind sie ein Angebot macht.
- **Keine blockierten Plätze.** Mehrfachzusagen und langwierige Nachrückverfahren entfallen.
- **Schnell.** Innerhalb einer Woche nach dem Stichtag für die Vormerkung sind alle Plätze vergeben.
- **Transparent.** Weil Mehrfachanmeldungen bereinigt sind, zeigt das Ergebnis, wie viele Plätze vor Ort tatsächlich fehlen – eine belastbare Grundlage für die Bedarfsplanung.
- **Stabil.** Wünscht sich eine Familie eine andere Kita mehr als die erhaltene, hat sich diese Kita nach ihren eigenen Kriterien für andere Kinder entschieden. Nachträgliches Umsortieren entfällt.

## Für Eltern

Bei der Vormerkung geben Sie **eine Wunschliste** ab: die Kitas und Kindertagespflegepersonen, die für Ihr Kind infrage kommen, in der Reihenfolge Ihrer Wünsche. Alles Weitere erledigt KitaMatch für Sie.

- **Automatische Rückmeldung.** Ein Angebot Ihrer Wunsch-Kita Nr. 1 wird sofort zur endgültigen Zusage. Jedes andere Angebot wird für Sie gehalten, bis ein besseres kommt. Einen gehaltenen Platz geben Sie also nur für einen besseren ab.
- **Schnelle Gewissheit.** Eine Woche nach dem Stichtag für die Vormerkung steht fest, wo Ihr Kind einen Platz hat.

> [!TIP]
> Ordnen Sie die Liste nach Ihren tatsächlichen Wünschen. Setzen Sie alle Einrichtungen darauf, deren Angebot Sie annehmen würden – und nur diese. Angebote werden automatisch und verbindlich für Sie angenommen.

## So funktioniert die Vergabe

KitaMatch arbeitet in Runden. Die Bildschirmfotos aus der Demo-Version zeigen das Verfahren aus Sicht einer Kita.

### Schritt 1: Bewerberliste hochladen

Die Kita lädt die Liste aller Kinder hoch, die für sie vorgemerkt sind.

![KitaMatch-Demo, Schritt 1: Bewerberliste hochladen](documents/img/schritt-1-bewerberliste.png)

### Schritt 2: Verfügbare Plätze anlegen

Für jede Gruppe legt die Kita die freien Plätze fest, getrennt nach Betreuungsbeginn (Quartal Q1–Q4) und -umfang (halbtags/ganztags).

![KitaMatch-Demo, Schritt 2: Verfügbare Plätze anlegen](documents/img/schritt-2-plaetze.png)

### Schritt 3: Angebote machen

Die Kita wählt nach ihren eigenen Aufnahmekriterien Kinder aus und macht ihnen ein verbindliches Angebot mit Beginn und Umfang; das Angebotsfenster zeigt dabei die Wünsche der Familie. Kinder, denen sie (noch) kein Angebot machen möchte, setzt sie auf die Warteliste.

![KitaMatch-Demo, Schritt 3: Angebote machen](documents/img/schritt-3-angebote.png)

### Schritt 4: Automatisierte Rückmeldung der Eltern erhalten

Die Antworten der Eltern ergeben sich automatisch aus ihren Wunschlisten; niemand muss Fristen abwarten oder nachtelefonieren. Grün markiert sind **endgültige Zusagen**, blau **gehaltene Angebote**, die die Familie noch für ein besseres abgeben kann.

![KitaMatch-Demo, Schritt 4: Automatisierte Rückmeldung der Eltern (basierend auf Wunschlisten) erhalten](documents/img/schritt-4-rueckmeldung.png)

### Schritt 5: Schritte 3 und 4 wiederholen

Abgelehnte oder später freigegebene Plätze bietet die Kita in der nächsten Runde erneut an. Das Verfahren endet, wenn alle Plätze vergeben sind oder keine Kita mehr Angebote machen möchte.

![KitaMatch-Demo, Schritt 5: Schritte 3 und 4 wiederholen](documents/img/schritt-5-wiederholen.png)


Der Ablauf im Überblick:

![Ablauf der Platzvergabe: Die Kitas machen Platzangebote. Auf Basis der hinterlegten Elternpräferenzen wird für die Eltern das beste Angebot gehalten, alle übrigen Angebote werden abgelehnt. Gibt es noch Kitas mit freien Plätzen, beginnt die nächste Runde. Andernfalls endet das Verfahren: Die Kitas haben eine Liste von Angeboten, die den Eltern unterbreitet werden.](documents/img/vergabe-ablauf.svg)


## Wissenschaftliche Grundlage

KitaMatch setzt einen Mechanismus um, der in einem wissenschaftlichen Fachartikel veröffentlicht wurde:

> Reischmann, T., Klein, T. & Giegerich, S. (2021). A Deferred Acceptance Mechanism for Decentralized, Fast, and Fair Childcare Assignment. *Journal of Mechanism and Institution Design*, 6(1), 59–100. [Zum Artikel](https://doi.org/10.22574/jmid.2021.12.003)

Der Mechanismus ist eine rundenbasierte, dezentrale Variante des Deferred-Acceptance-Algorithmus („verzögerte Annahme“) von David Gale und Lloyd S. Shapley. Für die Theorie stabiler Zuordnungen und die Praxis des Marktdesigns erhielten Shapley und Alvin E. Roth 2012 den Nobelpreis für Wirtschaftswissenschaften. Eine deutschsprachige Einführung gibt:

> Kübler, D. (2012). Stabile Allokationen und Matching-Märkte – Zum Nobelpreis für Wirtschaftswissenschaften an Lloyd S. Shapley und Alvin E. Roth. *Wirtschaftsdienst*, 92(12), 843–847. [Zum Artikel](https://www.wirtschaftsdienst.eu/inhalt/jahr/2012/heft/12/beitrag/stabile-allokationen-und-matching-maerkte.html)

<details>
<summary><b>KitaMatch zitieren (BibTeX)</b></summary>

```bibtex
@article{reischmann2021deferred,
  author  = {Reischmann, Tobias and Klein, Thilo and Giegerich, Sven},
  title   = {A Deferred Acceptance Mechanism for Decentralized, Fast, and Fair Childcare Assignment},
  journal = {Journal of Mechanism and Institution Design},
  volume  = {6},
  number  = {1},
  pages   = {59--100},
  year    = {2021},
  doi     = {10.22574/jmid.2021.12.003}
}
```

</details>

## Dokumentation

Die Dokumentation zur Einführung von KitaMatch wurde von der Bertelsmann Stiftung gefördert.

- **Leitfaden der Bertelsmann Stiftung** (Sieker & Gundlach, 2023): [*Die KitaMatch-Software. Wegweiser für eine schnelle, faire und transparente Kitaplatzvergabe*](https://www.bertelsmann-stiftung.de/de/publikationen/publikation/did/die-kitamatch-software) – für Jugendämter und Träger, die eine koordinierte Vergabe einführen möchten
- **Manual des ZEW** (Caspari, Greshake, Klein & Riehm, 2023): [*Best Practices für die Kitaplatzvergabe in Deutschland*](https://matchingtools.de/wp-content/uploads/2026/02/BestPractices_Kitaplatzvergabe_Manual.pdf) (PDF) – für die praktische Umsetzung vor Ort

## Zum Hören und Lesen

- 🎧 **Zum Reinhören:** [ZEW-Podcast „Auf die Plätze, fertig, los? So gelingt die Kitaplatzvergabe“](https://www.zew.de/publikationen/prof-dr-thilo-klein-auf-die-plaetze-fertig-los-so-gelingt-die-kitaplatzvergabe) mit Prof. Dr. Thilo Klein
- 📄 **Zum Nachlesen:** [ZEW policy brief „Dezentrale Kitaplatzvergabe ohne Warteschlange: Ein Leitfaden“](https://www.zew.de/publikationen/dezentrale-kitaplatzvergabe-ohne-warteschlange-ein-leitfaden) (Fugger, Klein & Riehm, Nr. 17-04)

## KitaMatch in Ihrer Stadt

Kommunen können KitaMatch auf zwei Wegen nutzen:

| | **Selbst betreiben** | **Als Software-as-a-Service** |
|---|---|---|
| **Angebot** | Quellcode frei nutzbar unter MIT-Lizenz; das Hosting übernimmt die Kommune oder ihr IT-Dienstleister | Betrieb und Hosting durch die MatchingTools GmbH, ein Start-up des ZEW (seit 2026) |
| **Ansprechpartner** | Prof. Dr. Thilo Klein | MatchingTools GmbH |
| **Kontakt** | [klein.uk/de](https://klein.uk/de/) | [matchingtools.de/kitamatch](https://matchingtools.de/kitamatch/) |

## Für Entwicklerinnen und Entwickler

Der Code in diesem Repository entspricht dem archivierten Stand der ursprünglichen Webanwendung (letzter Commit: April 2019) und wird hier nicht weiterentwickelt.

- **Architektur:** Laravel 5.6 (PHP 7, MVC), MySQL, Bootstrap 4, Laravel Mix
- **Matching:** Der `MatchingController` ruft für den Deferred-Acceptance-Schritt die MatchingTools-API auf (`api.matchingtools.org`), die auf dem R-Paket [matchingMarkets](https://github.com/thiloklein/matchingMarkets) basiert. Für einen eigenen Betrieb muss dieser Dienst erreichbar sein oder durch eine eigene Implementierung ersetzt werden.
- **Dokumentation im Repository:** [documents/manual.md](documents/manual.md) (Aufbau, Migrationen, Testdaten) und [documents/db_manual.md](documents/db_manual.md) (Datenbankschema, Statuscodes). Die Code-Dokumentation wird mit Sami erzeugt: `php sami.phar update sami.config.php`.

```bash
composer install
npm install && npm run prod
# .env anlegen (APP_KEY, DB_*, MAIL_*, GOOGLE_RECAPTCHA_SECRET), dann:
php artisan key:generate
php artisan migrate --seed   # Datenbank mit Testdaten anlegen
php artisan serve
```

Die Abhängigkeiten entsprechen dem Stand von 2019. Für aktuelle PHP-Versionen sind Anpassungen nötig.

## Lizenz

KitaMatch steht unter der [MIT-Lizenz](LICENSE).

## In English

KitaMatch is open-source software for the fair, transparent and fast allocation of childcare places. Childcare centres make offers in rounds, and parents' responses are automated on the basis of their ranked wish lists. The software implements a decentralised, multi-round variant of the deferred acceptance algorithm ([Reischmann, Klein & Giegerich, 2021](https://doi.org/10.22574/jmid.2021.12.003)). As of January 2026, it is used in 11 German municipalities to allocate all places across providers within one week of the registration deadline. This repository holds the archived source code; for deployments, see the contacts [above](#kitamatch-in-ihrer-stadt).

---

<sub>KitaMatch wurde im Forschungsbereich Marktdesign am [ZEW – Leibniz-Zentrum für Europäische Wirtschaftsforschung Mannheim](https://www.zew.de/) entwickelt.</sub>
