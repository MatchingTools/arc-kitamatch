<p align="center">
  <a href="#kitamatch-in-ihrer-stadt">
    <img src="documents/img/kitamatch-banner.png" alt="KitaMatch – Koordinierte Kitaplatzvergabe für Ihre Stadt. Kontaktieren Sie uns!" width="100%">
  </a>
</p>

# KitaMatch

[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-blue)](#lizenz)
[![Status: archiviert](https://img.shields.io/badge/Status-archiviert-lightgrey)](#für-entwicklerinnen-und-entwickler)
[![Publikation: JMID 2021](https://img.shields.io/badge/Publikation-JMID%202021-8a3ab9)](https://doi.org/10.22574/jmid.2021.12.003)

**Open-Source-Software für die schnelle, faire und transparente Vergabe von Kitaplätzen.**

Viele Eltern melden ihr Kind bei mehreren Kitas gleichzeitig an. Die Folge: Manche Familien halten mehrere Zusagen, andere warten monatelang, und Kitas wissen nicht, ob ihre Zusagen angenommen werden. KitaMatch löst dieses Problem. Alle Kitas und Kindertagespflegepersonen einer Kommune vergeben ihre Plätze in einem gemeinsamen, rundenbasierten Verfahren. Die Kitas machen Angebote, und die Antworten der Eltern ergeben sich automatisch aus deren Wunschliste. So hält jede Familie höchstens einen Platz, und frei werdende Plätze werden sofort weitervergeben.

> [!NOTE]
> Dieses Repository enthält den **archivierten Quellcode** der ursprünglichen KitaMatch-Webanwendung. Wenn Sie KitaMatch in Ihrer Kommune einsetzen möchten, finden Sie die Ansprechpartner unter [KitaMatch in Ihrer Stadt](#kitamatch-in-ihrer-stadt).

**[Auf einen Blick](#auf-einen-blick) · [Für Jugendämter und Träger](#für-jugendämter-und-träger) · [Für Eltern](#für-eltern) · [So funktioniert die Vergabe](#so-funktioniert-die-vergabe) · [Wissenschaftliche Grundlage](#wissenschaftliche-grundlage) · [Dokumentation](#dokumentation) · [KitaMatch in Ihrer Stadt](#kitamatch-in-ihrer-stadt)**

---

## Auf einen Blick

| 11 Kommunen | 1 Woche | Alle Plätze | Open Source |
|:---:|:---:|:---:|:---:|
| nutzen KitaMatch (Stand: Januar 2026), u. a. Kaiserslautern, Tübingen und der Kreis Steinfurt | nach dem Stichtag für die Vormerkung sind alle Plätze vergeben | aller Kitas und Kindertagespflegepersonen, trägerübergreifend und freiwillig | MIT-Lizenz: selbst betreiben oder als Service nutzen |

## Für Jugendämter und Träger

- **Ein Verfahren für alle Plätze.** Kitas aller Träger und Kindertagespflegepersonen vergeben ihre Plätze gemeinsam in einem koordinierten Verfahren.
- **Trägerautonomie bleibt gewahrt.** Jede Einrichtung entscheidet weiterhin selbst und nach ihren eigenen Aufnahmekriterien, welchem Kind sie ein Angebot macht.
- **Keine blockierten Plätze.** Jede Familie hält höchstens ein Angebot. Mehrfachzusagen und langwierige Nachrückverfahren entfallen, und frei werdende Plätze gehen sofort in die nächste Runde.
- **Schnell.** Innerhalb einer Woche nach dem Stichtag für die Vormerkung sind alle Plätze vergeben.
- **Transparent.** Weil Mehrfachanmeldungen bereinigt sind, zeigt das Ergebnis, wie viele Plätze vor Ort tatsächlich fehlen. Das ist eine belastbare Grundlage für die Bedarfsplanung.
- **Stabil.** Am Ende gibt es kein Paar aus Kita und Familie, das einander der erhaltenen Zuordnung vorgezogen hätte. Ein nachträgliches Umsortieren ist nicht nötig.

## Für Eltern

Bei der Vormerkung geben Sie **eine Wunschliste** ab: die Kitas und Kindertagespflegepersonen, die für Ihr Kind infrage kommen, in der Reihenfolge Ihrer Wünsche. Alles Weitere erledigt KitaMatch für Sie.

- **Automatische Rückmeldung.** Erhält Ihr Kind ein Angebot, gleicht KitaMatch es mit Ihrer Wunschliste ab. Ein Angebot Ihrer Wunsch-Kita Nr. 1 wird sofort zur endgültigen Zusage. Jedes andere passende Angebot wird für Sie gehalten, bis gegebenenfalls ein besseres kommt.
- **Sie verlieren nichts.** Ein gehaltenes Angebot wird nur dann freigegeben, wenn Sie gleichzeitig ein besseres erhalten.
- **Schnell Gewissheit.** Eine Woche nach dem Stichtag für die Vormerkung steht fest, wo Ihr Kind einen Platz hat.

> [!TIP]
> Ordnen Sie Ihre Wunschliste so, wie es Ihren tatsächlichen Wünschen entspricht. Nehmen Sie alle Einrichtungen auf, deren Angebot Sie annehmen würden, und nur diese, denn Angebote werden automatisch und verbindlich für Sie angenommen.


## So funktioniert die Vergabe

KitaMatch arbeitet in Runden. Die folgenden Bildschirme stammen aus der Demo-Version und zeigen das Verfahren aus Sicht einer Kita.

### Schritt 1: Bewerberliste hochladen

Die Kita lädt ihre Bewerberliste in KitaMatch, also alle Kinder, die für diese Einrichtung vorgemerkt sind.

<p align="center">
<img src="documents/img/schritt-1-bewerberliste.png" alt="KitaMatch-Demo, Schritt 1: Bewerberliste hochladen" width="75%">
</p>

### Schritt 2: Verfügbare Plätze anlegen

Für jede Gruppe legt die Kita fest, wie viele Plätze frei sind, getrennt nach Betreuungsbeginn (Quartal Q1 bis Q4) und Betreuungsumfang (halbtags oder ganztags).

<p align="center">
  <img src="documents/img/schritt-2-plaetze.png" alt="KitaMatch-Demo, Schritt 2: Verfügbare Plätze anlegen" width="75%">
</p>


### Schritt 3: Angebote machen

Die Kita wählt nach ihren eigenen Aufnahmekriterien Kinder aus der Bewerberliste aus und macht ihnen ein verbindliches Angebot mit Beginn und Umfang. Das Angebotsfenster zeigt dabei, welchen Betreuungsbeginn und -umfang die Familie bevorzugt. Kinder, denen die Kita (noch) kein Angebot machen möchte, setzt sie auf die Warteliste.

<p align="center">
<img src="documents/img/schritt-3-angebote.png" alt="KitaMatch-Demo, Schritt 3: Angebote machen" width="75%">
</p>

### Schritt 4: Automatisierte Rückmeldung der Eltern erhalten

Die Antworten der Eltern ergeben sich automatisch aus ihren Wunschlisten. Niemand muss Fristen abwarten oder nachtelefonieren. Ein Angebot wird entweder zur **endgültigen Zusage** (etwa wenn die Kita der Erstwunsch der Familie ist), zum **gehaltenen Angebot** (die Familie hält es, bis sie eventuell ein besseres erhält) oder automatisch abgelehnt.

<p align="center">
<img src="documents/img/schritt-4-rueckmeldung.png" alt="KitaMatch-Demo, Schritt 4: Automatisierte Rückmeldung der Eltern (basierend auf Wunschlisten) erhalten" width="75%">
</p>


### Schritt 5: Schritte 3 und 4 wiederholen

Wird ein Angebot abgelehnt oder später zugunsten eines besseren freigegeben, ist der Platz wieder frei, und die Kita macht in der nächsten Runde ein neues Angebot. Das Verfahren endet, wenn alle Plätze vergeben sind oder keine Kita mehr Angebote machen möchte.

<p align="center">
<img src="documents/img/schritt-5-wiederholen.png" alt="KitaMatch-Demo, Schritt 5: Schritte 3 und 4 wiederholen" width="75%">
</p>

## Wissenschaftliche Grundlage

KitaMatch setzt einen Mechanismus um, der in einem wissenschaftlichen Fachartikel veröffentlicht wurde:

> Reischmann, T., Klein, T. & Giegerich, S. (2021). A Deferred Acceptance Mechanism for Decentralized, Fast, and Fair Childcare Assignment. *Journal of Mechanism and Institution Design*, 6(1), 59–100. [Zum Artikel](https://doi.org/10.22574/jmid.2021.12.003)

Der Mechanismus ist eine rundenbasierte, dezentrale Variante des Deferred-Acceptance-Algorithmus („verzögerte Annahme“): Die Kitas machen Angebote, und die Familien halten jeweils das beste vorläufig fest. Der Algorithmus geht auf David Gale und Lloyd S. Shapley zurück. Für die Theorie stabiler Allokationen und die Praxis des Marktdesigns erhielten Lloyd S. Shapley und Alvin E. Roth 2012 den Nobelpreis für Wirtschaftswissenschaften. Eine deutschsprachige Einführung gibt:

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

Die Dokumentation wurde von der Bertelsmann Stiftung gefördert.

- **Leitfaden der Bertelsmann Stiftung:** Sieker, F. & Gundlach, J. (2023). [*Die KitaMatch-Software. Wegweiser für eine schnelle, faire und transparente Kitaplatzvergabe.*](https://www.bertelsmann-stiftung.de/de/publikationen/publikation/did/die-kitamatch-software) Gütersloh: Bertelsmann Stiftung. Für Jugendämter und Träger, die eine koordinierte Vergabe einführen möchten.
- **Manual des ZEW:** Caspari, G., Greshake, S., Klein, T. & Riehm, T. (2023). [*Best Practices für die Kitaplatzvergabe in Deutschland*](https://matchingtools.de/wp-content/uploads/2026/02/BestPractices_Kitaplatzvergabe_Manual.pdf) (PDF). Mannheim: ZEW. Für die praktische Umsetzung vor Ort.

## Zum Hören und Lesen

- 🎧 **Zum Reinhören:** [ZEW-Podcast „Auf die Plätze, fertig, los? So gelingt die Kitaplatzvergabe“](https://www.zew.de/publikationen/prof-dr-thilo-klein-auf-die-plaetze-fertig-los-so-gelingt-die-kitaplatzvergabe) mit Prof. Dr. Thilo Klein
- 📄 **Zum Nachlesen:** [ZEW policy brief „Dezentrale Kitaplatzvergabe ohne Warteschlange: Ein Leitfaden“](https://www.zew.de/publikationen/dezentrale-kitaplatzvergabe-ohne-warteschlange-ein-leitfaden) (Fugger, Klein & Riehm, Nr. 17-04)

## KitaMatch in Ihrer Stadt

KitaMatch ist Open-Source-Software. Kommunen haben zwei Möglichkeiten, sie zu nutzen:

| | **Selbst betreiben** | **Als Software-as-a-Service** |
|---|---|---|
| **Angebot** | Quellcode frei nutzbar unter MIT-Lizenz; das Hosting übernimmt die Kommune oder ihr IT-Dienstleister | Betrieb und Hosting durch die MatchingTools GmbH, ein Start-up des ZEW (seit 2026) |
| **Ansprechpartner** | Prof. Dr. Thilo Klein, ZEW Mannheim | Dr. Gian Caspari, MatchingTools GmbH |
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

KitaMatch ist Open-Source-Software unter der [MIT-Lizenz](https://opensource.org/license/mit).

## In English

KitaMatch is open-source software for the fair, transparent and fast allocation of childcare places. Childcare centres make offers in rounds, and parents' responses are automated on the basis of their ranked wish lists. The software implements a decentralised, multi-round variant of the deferred acceptance algorithm ([Reischmann, Klein & Giegerich, 2021](https://doi.org/10.22574/jmid.2021.12.003)). As of January 2026, it is used in 11 German municipalities to allocate all places across providers within one week of the registration deadline. This repository holds the archived source code; for deployments, see the contacts [above](#kitamatch-in-ihrer-stadt).

---

<sub>KitaMatch wurde im Forschungsbereich Marktdesign am [ZEW – Leibniz-Zentrum für Europäische Wirtschaftsforschung Mannheim](https://www.zew.de/) entwickelt.</sub>
