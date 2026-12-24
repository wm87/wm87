# Hallo, ich bin Matthias

**Ich baue Software von der Datenbank bis zur Karte im Browser, teste sie und probe den Ernstfall.**

📫 **Kontakt:** [mwf102.mw@gmail.com](mailto:mwf102.mw@gmail.com)

<img src="bilder/titelbild.webp" alt="Sechs Kartenausschnitte aus meinen Projekten: Geländeschummerung, Dresdner Zwinger im Liegenschaftskataster, Höhenrelief, Hamburg Hauptbahnhof vom eigenen Kartenserver, Vegetationsindex und Hamburger Hafen im Kataster">

<sub>Alles aus meinen Projekten: [Gelände](https://github.com/wm87/dgm1_sn-opendata) · [Kataster Sachsen](https://github.com/wm87/alkis_sn-wms) · [Relief](https://github.com/wm87/raster-impress) · [eigener Kartenserver](https://github.com/wm87/switch2osm_germany) · [Vegetation](https://github.com/wm87/raster-impress) · [Kataster Hamburg](https://github.com/wm87/alkis_hh-wms)</sub>

Behörden veröffentlichen erstaunlich viel: Höhenmodelle, Liegenschaftskataster, Luftbilder, Wetterreihen. Oft steckt es in ZIP-Archiven und Spezialformaten. Mich reizt der Weg von dort bis zu einer Karte, die jeder versteht. Unterwegs brauche ich Linux, Datenbanken, Automatisierung und inzwischen auch viel Web.

## Was mich begeistert

- **Software, die hält.** Meine Webanwendungen werden bei jeder Änderung automatisch getestet. Bei Datenbanken probe ich den Ernstfall: Daten absichtlich löschen und auf einen Zeitpunkt genau zurückholen.
- **Offene Daten sichtbar machen.** Aus Textdateien mit Höhenpunkten wird ein Gelände, aus Wetterarchiven die Antwort, wie stark sich ein Ort erwärmt hat.
- **Verstehen, was darunter läuft.** Deshalb baue ich GDAL und MapServer aus dem Quelltext, setze einen eigenen Kartenserver auf und zeichne eine Stadt in WebGL ohne 3D-Bibliothek.

## Zum Ausprobieren

Sechs Anwendungen, ohne Anmeldung, direkt im Browser. Ein Klick aufs Bild startet die Demo.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://wm87.github.io/sentinel/"><img src="bilder/sentinel.webp" alt="SENTINEL: Neon-Globus mit Erdbeben entlang der Plattengrenzen"></a>

**SENTINEL** · [Code](https://github.com/wm87/sentinel)

Wo bebt, brennt und stürmt es gerade? Meldungen von USGS, NASA und GDACS live auf einem drehbaren Globus.

<sub>TypeScript · MapLibre · WebGL 2</sub>
</td>
<td width="50%" valign="top">
<a href="https://wm87.github.io/buergerportal/"><img src="bilder/buergerportal.webp" alt="Bürger Portal Leipzig: 3D-Modell der Innenstadt bei Nacht"></a>

**Bürger Portal Leipzig** · [Code](https://github.com/wm87/buergerportal)

Anliegen auf der Karte einreichen, abstimmen und bis zum Beschluss verfolgen. Mit 24.000 Gebäuden in 3D. Eine unabhängige Demo mit erfundenen Anliegen.

<sub>Django · PostgreSQL · React · OpenLayers</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://wm87.github.io/clima-chart/"><img src="bilder/klimachart.webp" alt="KlimaChart: Deutschland als rotes Relief, darunter Klimastreifen"></a>

**KlimaChart** · [Code](https://github.com/wm87/clima-chart)

Wie stark hat sich Ihr Ort erwärmt? Messwerte von über 1.100 Stationen des Deutschen Wetterdienstes, Jahr für Jahr.

<sub>Python · TypeScript · Leaflet</sub>
</td>
<td width="50%" valign="top">
<a href="https://wm87.github.io/covid-insights-dashboard/"><img src="bilder/covid-insights.webp" alt="COVID Insights: Weltkarte aus Lichtern, eines je 1.000 Fälle"></a>

**COVID Insights** · [Code](https://github.com/wm87/covid-insights-dashboard)

Drei Jahre Pandemie als Lichtermeer, ein Licht für je 1.000 Fälle. Dazu Verlauf, Karte und Länder im Vergleich.

<sub>TypeScript · Daten der Johns Hopkins University</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://wm87.github.io/calculator-js/"><img src="bilder/fx-007.webp" alt="FX-007: drei Ansichten des Taschenrechners mit Matrix, Fraktal und Funktionsgraph"></a>

**FX-007** · [Code](https://github.com/wm87/calculator-js)

Ein Taschenrechner, der exakt rechnet: √8 + √2 ergibt 3√2 und nicht 4,2426. Mit Rechenweg, Graphen und Fraktalen.

<sub>TypeScript</sub>
</td>
<td width="50%" valign="top">
<a href="https://wm87.github.io/onepager-hair-design/"><img src="bilder/hair-design.webp" alt="Hair Design DD: geflochtene blonde Haarsträhne zum Kämmen und Färben"></a>

**Hair Design DD** · [Code](https://github.com/wm87/onepager-hair-design)

Muster-Website für einen erfundenen Friseursalon. Die Strähne lässt sich kämmen, schneiden, färben und flechten.

<sub>Astro · TypeScript · WebGL</sub>
</td>
</tr>
</table>

## Geodaten

| Projekt | Was es macht |
| --- | --- |
| [ALKIS Sachsen](https://github.com/wm87/alkis_sn-wms) und [Hamburg](https://github.com/wm87/alkis_hh-wms) | Liegenschafts&shy;kataster aus NAS-Dateien in PostGIS laden und als WMS ausliefern |
| [DGM1 Sachsen](https://github.com/wm87/dgm1_sn-opendata) | Höhenpunkte im Metermaß parallel verarbeiten, bis zur fertigen Schummerung für QGIS |
| [OSM-Kartenserver](https://github.com/wm87/switch2osm_germany) | Eigene Kartenkacheln für ganz Deutschland, vom Import bis zur Auslieferung |
| [WMS aus Open Data](https://github.com/wm87/wms-opendata) | Boden&shy;richtwerte, Umgebungs&shy;lärm und Freizeit&shy;informationen als Kartendienste in Docker |
| [Gebäude aus Luftbildern](https://github.com/wm87/unet-building-footprints) | U-Net, das Gebäude&shy;grundrisse erkennt und angibt, wie sicher es sich ist |
| [Bündelblock&shy;ausgleichung](https://github.com/wm87/triangulation) | Kamera&shy;positionen und Gelände&shy;punkte aus Bild&shy;messungen berechnen, in Java |
| [GDAL und MapServer bauen](https://github.com/wm87/compile_gdal_mapserver) | Die ganze Werkzeug&shy;kette aus dem Quelltext, samt Tests |

## Betrieb und Ausfallsicherheit

| Projekt | Was es macht |
| --- | --- |
| [PostgreSQL wieder&shy;herstellen](https://github.com/wm87/desaster-recovery-pg) | Datenverlust simulieren und auf einen Zeitpunkt genau zurück&shy;springen |
| [PostgreSQL-Cluster](https://github.com/wm87/postgres-ha-failover-4nodes) | Vier Knoten mit Patroni, etcd und HAProxy, die sich selbst einen neuen Leader wählen *(in Arbeit)* |
| [Selbst&shy;heilende Server](https://github.com/wm87/ansible-self-healing-infrastructure) | Prometheus schlägt Alarm, ein Skript behebt den Ausfall, Grafana zeigt den Verlauf *(in Arbeit)* |
| [Security-Audit](https://github.com/wm87/ansible-security-audit) | Linux-Server mit Ansible prüfen, Ergebnis als HTML-Bericht |
| [Zertifikate prüfen](https://github.com/wm87/certificate-audit) | Ablaufende TLS-Zertifikate finden, bevor es jemand anderes tut |

## Mein Weg hier

- **2021** erste Werkzeuge in C#: [Subnetz-Rechner](https://github.com/wm87/Subnetting_IPv6) und [Host-Scanner](https://github.com/wm87/HostScanner)
- **2025** amtliche Geodaten: Kataster, Höhenmodelle, Kartendienste
- **Winter 2025/26** Automatisierung, Datenbanken und Ausfallsicherheit, nebenbei Brettspiele wie [Backgammon](https://github.com/wm87/modern-backgammon) und [Mühle](https://github.com/wm87/modern-muehle)
- **Dezember 2026** vor allem Webanwendungen, in denen vieles davon zusammenkommt

**Nicht öffentlich, aber in Arbeit:** GeoPortal-DE, ein Browser-GIS für die Kartendienste von Bund und Ländern, und GEO//META-DE, ein Katalog mit Editor für deren Metadaten.

## Womit ich arbeite

**Geodaten** PostGIS, GDAL, MapServer, GeoServer, QGIS, MapLibre, OpenLayers<br>
**Betrieb** Linux, Bash, Ansible, Docker, PostgreSQL, HAProxy, Prometheus, Grafana<br>
**Entwicklung** Python, TypeScript, Java, C#

Bei den aktuellen Webanwendungen arbeite ich mit KI (Claude Code), das steht auch offen in den Commits. Automatische Tests laufen dort bei jeder Änderung.

---

Fragen, Fehler gefunden oder eine Idee? Schreib mir an [mwf102.mw@gmail.com](mailto:mwf102.mw@gmail.com) oder eröffne ein Issue im passenden Projekt.

<sub>Kartendaten im Titelbild: © GeoSN, dl-de/by-2-0 · © Freie und Hansestadt Hamburg, LGV, dl-de/by-2-0 · © OpenStreetMap-Mitwirkende, ODbL. Alle Ausschnitte bearbeitet.</sub>
