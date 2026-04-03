Hier ist der **komplette Projektplan** auf Basis eurer bisherigen Erkenntnisse.

# Projektname

**AI Rotoscope / Personen-Freistellung für Video mit transparentem Export**

# 1. Ziel des Projekts

Ziel ist eine Pipeline, die aus einem normalen Video eine **saubere Freistellung von Personen** erzeugt und als Ergebnis ein **Video mit transparentem Hintergrund** ausgibt.
Für die tägliche Arbeit gibt es zusätzlich eine **schnelle Vorschau-Ausgabe**, damit ihr nicht für jeden Test einen teuren Final-Render rechnen müsst.

Technisch stützt sich das Projekt auf:

* **Python** als Orchestrierungssprache
* **PyTorch + SAM 2.1** für die eigentliche Segmentierung von Bild und Video
* **OpenCV + NumPy** für Dekodierung, Vorverarbeitung, Motion-Schätzung und Masken-Nachbearbeitung
* **FastAPI** als produktive API-Schicht
* **Streamlit** als interne Bedien- und Debug-Oberfläche
* **Pandas + Matplotlib** für Messung, Benchmarks und Qualitätsanalyse
  SAM 2 ist offiziell für **promptbare Segmentierung in Bildern und Videos** ausgelegt, FastAPI bringt automatische interaktive API-Dokumentation mit, und Streamlit arbeitet mit einem **Rerun-Modell** plus Session State/Caching, was für ein internes Tool gut passt, aber sauber entworfen werden muss. ([[GitHub](https://github.com/facebookresearch/sam2?utm_source=chatgpt.com)][1])

# 2. Produktvision

Das Produkt soll am Ende drei Dinge zuverlässig können:

**Erstens:** Person oder mehrere Personen in einem Video freistellen.
**Zweitens:** die Maske zeitlich stabil über das Video führen, ohne starkes Flackern.
**Drittens:** zwei Ausgabewege liefern:

* **Preview-Video** für schnelles Prüfen
* **Final Alpha Video** mit transparentem Hintergrund

Der transparente Final-Export sollte als **Alpha-fähiges Zielformat** ausgegeben werden, nicht als H.264-Master. Für diesen Zweck ist **Apple ProRes 4444** geeignet, weil Apple ProRes 4444 bzw. 4444 XQ explizit Alphakanäle unterstützt. ([[Apple Support](https://support.apple.com/en-us/102207?utm_source=chatgpt.com)][2])

# 3. Fachlicher Scope

## Im Scope

* Freistellung von Personen in Video
* Halbautomatische Initialisierung per Prompt
* Masken-Propagation über Videoframes
* Motion-Schätzung zur Stabilisierung oder Beschleunigung
* Preview vs. Final Render
* Transparenter Export mit Alphakanal
* Interne UI für Debugging und manuelle Korrekturen
* API für Jobs, Status und Artefakte

## Nicht im Scope für Phase 1

* Vollautomatische universelle Objekterkennung aller Klassen
* Hollywood-reife Haar-/Motion-Blur-Separation in jedem Grenzfall
* Multi-User-Cloud-Betrieb mit verteilter Job-Queue
* Mobile App
* Komplettes Tracking beliebiger Accessoires ohne zusätzliche Logik

# 4. Technische Leitentscheidungen

## 4.1 PNG-Sequenz nur optional

Die Umwandlung des gesamten Videos in durchnummerierte PNGs ist für Debugging, Reproduzierbarkeit und manuelle Korrektur sehr nützlich. Für den produktiven Pfad sollte sie aber **optional** sein, weil sonst sehr viel I/O und Speicherlast entsteht.

Darum gibt es zwei Modi:

* **Debug/Research Mode:** Video → PNG-Sequenz
* **Fast/Production Mode:** direkte Frame-Dekodierung ohne PNG-Zwischenspeicherung

## 4.2 Gesichtserkennung nicht als Hauptlogik

Die Idee, mit OpenCV Gesichter zu erkennen, ist brauchbar als **Seed-Hilfe**, aber für „Person freistellen“ zu eng. Ein Gesicht ist nur ein kleiner Teil der Person.
Daher gilt:

* Gesichtserkennung ist **optional**
* Besser ist eine **Initial-Box / ROI**
* Für schwierige Clips kann die Person manuell auf einem Keyframe angepromptet werden

## 4.3 SAM 2.1 ist der Hauptmotor

SAM 2 ist nicht nur ein Bildsegmentierer, sondern ausdrücklich auch für **Video-Segmentierung** gedacht. Genau deshalb sollte nicht jeder Frame isoliert segmentiert werden, sondern die Architektur muss den **Video-Predictor / die Propagation** als Hauptweg behandeln. ([[GitHub](https://github.com/facebookresearch/sam2?utm_source=chatgpt.com)][1])

## 4.4 Motion-Schätzung ist Helfer, nicht Ersatz

Bewegungsinformationen sollen verwendet werden, um:

* Suchräume zu verkleinern
* Masken vorzuschieben
* zeitliche Stabilität zu verbessern
* Rechenzeit zu sparen

Die Hauptquelle der Maske bleibt aber SAM.
Für Bewegungsschätzung ist **optischer Fluss** in OpenCV ein natürlicher Weg; OpenCV dokumentiert dichten Optical Flow, etwa mit Farneback, als Flussfeld über alle Punkte im Frame. ([[OpenCV Dokumentation](https://docs.opencv.org/3.4/d4/dee/tutorial_optical_flow.html?utm_source=chatgpt.com)][3])

## 4.5 H.264 nur für Preview

H.264 bleibt im Projekt, aber **nur als Vorschauformat**.
Das Final-Ergebnis mit transparentem Hintergrund wird in einem Format mit Alpha exportiert, z. B. **ProRes 4444**. ([[Apple Support](https://support.apple.com/en-us/102207?utm_source=chatgpt.com)][2])

# 5. Zielarchitektur

## 5.1 Gesamtaufbau

Das Projekt wird in fünf Hauptschichten gegliedert:

### A. Core Processing

Hier passiert die eigentliche Arbeit.

* Frame Extraction
* Seed / ROI Detection
* SAM Segmentation
* Video Propagation
* Motion Estimation
* Mask Refinement
* Alpha Composition
* Rendering

### B. Application Orchestration

Steuert Jobs und Konfigurationen.

* Job starten
* Status verwalten
* Zwischenergebnisse sammeln
* Fehler behandeln
* Preview/Final unterscheiden

### C. API Layer

FastAPI für:

* Upload
* Job-Anlage
* Job-Status
* Artefakt-Download
* Logs / Telemetrie

[FastAPI](https://fastapi.tiangolo.com/features/?utm_source=chatgpt.com) ist dafür passend, weil es Typen-basiert arbeitet und automatisch interaktive Doku bereitstellt. ([FastAPI][4])

### D. Internal UI

Streamlit für:

* Video laden
* Keyframe wählen
* Prompt setzen
* Vorschau sehen
* Parameter justieren
* Fehlerfälle inspizieren

Das ist sinnvoll für eine interne Oberfläche, aber ihr müsst das Rerun-Verhalten mit Session State und Caching bewusst steuern. ([[Streamlit Dokumentation](https://docs.streamlit.io/develop/api-reference/caching-and-state?utm_source=chatgpt.com)][5])

### E. Analytics

Pandas + Matplotlib für:

* Laufzeiten
* GPU-/CPU-Zeiten
* Qualitätsmetriken
* Vergleich Preview vs Final
* Fehlerserien

# 6. Modulplan

Ich würde das Projekt in diese Module schneiden:

## 6.1 `video_io`

Verantwortung:

* Video lesen
* FPS, Auflösung, Codec-Metadaten
* Frames streamen
* optional PNG-Sequenz schreiben

Klassen:

* `VideoReader`
* `FrameExtractor`
* `PngSequenceWriter`

## 6.2 `seed_detection`

Verantwortung:

* Start-ROI bestimmen
* optional Gesichtserkennung
* manuelle Box/Punkte übernehmen

Klassen:

* `SeedDetector`
* `FaceSeedDetector`
* `ManualPromptAdapter`
* `PromptNormalizer`

## 6.3 `segmentation`

Verantwortung:

* SAM 2.1 initialisieren
* Prompts auf Keyframe anwenden
* Video-Propagation

Klassen:

* `SamImageSegmenter`
* `SamVideoSegmenter`
* `PromptSession`
* `SegmentationResult`

## 6.4 `motion`

Verantwortung:

* Bewegung zwischen Frames schätzen
* Maske vorschieben
* Suchfenster eingrenzen

Klassen:

* `OpticalFlowEstimator`
* `MaskWarpService`
* `MotionConfidenceEstimator`

## 6.5 `mask_refinement`

Verantwortung:

* Löcher schließen
* kleine Inseln entfernen
* Flackern reduzieren
* Kanten beruhigen

Klassen:

* `MaskCleaner`
* `TemporalSmoother`
* `EdgeRefiner`

## 6.6 `alpha_compositing`

Verantwortung:

* RGBA-Frames erzeugen
* Vordergrund transparent freistellen

Klassen:

* `AlphaComposer`
* `RgbaFrameBuilder`

## 6.7 `rendering`

Verantwortung:

* Preview-Video erstellen
* Final Alpha Video exportieren

Klassen:

* `PreviewRenderer`
* `AlphaRenderer`
* `RenderProfile`

## 6.8 `jobs`

Verantwortung:

* Jobstatus
* Fortschritt
* Dateipfade
* Artefakte
* Wiederaufnahme

Klassen:

* `JobService`
* `JobState`
* `ArtifactRegistry`

## 6.9 `api`

FastAPI-Endpunkte:

* `POST /jobs`
* `GET /jobs/{id}`
* `GET /jobs/{id}/artifacts`
* `POST /jobs/{id}/prompt`
* `POST /jobs/{id}/preview`
* `POST /jobs/{id}/finalize`

## 6.10 `ui`

Streamlit-Seiten:

* Upload & Projektstart
* Keyframe & Prompt
* Segmentation Debug
* Preview Render
* Final Export
* Performance Dashboard

# 7. Geplanter Verarbeitungsablauf

## Pipeline V1

1. Video öffnen
2. Frames lesen oder PNG-Cache aufbauen
3. Keyframe wählen
4. Person per Box/Punkte oder Hilfsdetektor initialisieren
5. SAM 2.1 auf dem Keyframe maskieren
6. Maske über Video propagieren
7. Motion-Schätzung als Unterstützung anwenden
8. Masken nachbearbeiten
9. RGBA-Frames erzeugen
10. Preview rendern
11. Final Alpha Video rendern

## Pipeline V2

Später zusätzlich:

* Re-Prompting an schwierigen Frames
* mehrere Objekte / Personen
* Batch-Verarbeitung
* automatische Qualitätswarnungen

# 8. Preview- und Final-Strategie

## Preview

Ziel: schnell Feedback bekommen.

Merkmale:

* reduzierte Auflösung
* ggf. jeder 2. oder 3. Frame
* aggressivere Vereinfachung
* normales H.264-Video
* keine Perfektion, aber gute Tendenz

## Final

Ziel: sauberes Ergebnis.

Merkmale:

* volle Auflösung
* volle Frame-Abdeckung
* stärkere Masken-Nachbearbeitung
* transparenter Export
* ProRes 4444 als Master

Das ist einer der wichtigsten Punkte des gesamten Projekts, weil ihr damit das Problem „stundenlang rechnen und trotzdem im Blindflug arbeiten“ sauber löst. Der Preview-Weg spart Zeit, der Final-Weg sichert Qualität.

# 9. Entwicklungsphasen

## Phase 0 – Projektaufbau

Ergebnis: lauffähiges Grundgerüst

Aufgaben:

* Repository-Struktur festlegen
* Python-Umgebung definieren
* Konfigurationssystem aufbauen
* Logging und Fehlerhandling einziehen
* Basis-CLI erstellen
* kleines Testvideo als Referenz

Deliverables:

* Projektgerüst
* Konfigurationen
* Smoke-Test „Video lesen“

## Phase 1 – Basis-Pipeline

Ergebnis: erstes Ende-zu-Ende-Demo

Aufgaben:

* Video dekodieren
* Keyframe extrahieren
* manuelle Box setzen
* SAM 2.1 auf Keyframe nutzen
* Propagation über kurzes Video
* Maske als Schwarzweiß-Preview speichern

Deliverables:

* E2E-Prototyp
* erste Segmentierung
* Debug-Artefakte

Erfolgskriterium:

* Eine Person kann in einem kurzen Video grundsätzlich freigestellt werden.

## Phase 2 – Motion & Maskenstabilität

Ergebnis: weniger Flackern, weniger Drift

Aufgaben:

* Optical Flow integrieren
* Masken-Warping testen
* zeitliche Glättung einbauen
* Morphologie und Cleanup

Deliverables:

* stabilere Masken
* Vergleich vorher/nachher
* Benchmark-Report

Erfolgskriterium:

* deutlich weniger Flackern bei Bewegung.

## Phase 3 – Preview Renderer

Ergebnis: schnelle Vorschau

Aufgaben:

* kleines Preview-Profil
* H.264-Export
* optional Wasserzeichen / Overlay für Debug
* schneller Durchlauf auf Testclips

Deliverables:

* Preview-Video
* Zeitmessungen
* Vergleich verschiedener Profile

Erfolgskriterium:

* ihr könnt innerhalb kurzer Zeit sehen, ob ein Clip grundsätzlich funktioniert.

## Phase 4 – Final Alpha Renderer

Ergebnis: transparenter Export

Aufgaben:

* RGBA-Frames bauen
* Alpha-Matte sauber anwenden
* Exportpfad für transparentes Video
* ProRes-4444-Master erzeugen

Deliverables:

* transparentes Finalvideo
* reproduzierbarer Exportprozess

Erfolgskriterium:

* der Hintergrund ist im Ergebnis tatsächlich transparent.

## Phase 5 – API

Ergebnis: systematisch bedienbares Backend

Aufgaben:

* Job-API mit FastAPI
* Status-Endpunkte
* Artefaktbereitstellung
* Fehlercodes und Logs

Deliverables:

* dokumentierte API
* interaktive Testbarkeit über `/docs`

## Phase 6 – Streamlit UI

Ergebnis: interne Arbeitsoberfläche

Aufgaben:

* Upload-Seite
* Prompt-Seite
* Preview-Seite
* Job-Monitoring
* Parameterpanel

Deliverables:

* interne Bedienoberfläche
* visuelle Debug-Möglichkeiten

## Phase 7 – Analytics & Härtung

Ergebnis: belastbares System

Aufgaben:

* Performance-Messung
* Qualitätsmetriken
* Vergleich verschiedener Profile
* Regressionstests
* Fehlersammlung typischer Clips

Deliverables:

* Benchmark-Bericht
* Qualitätsdashboard
* stabile Referenzfälle

# 10. Priorisierte Reihenfolge

Die sinnvolle Reihenfolge ist nicht „alles gleichzeitig“, sondern:

**Zuerst:**
manueller Prompt → SAM → Masken → Preview

**Dann:**
Motion → Stabilisierung → Alpha Export

**Danach:**
API → Streamlit → Analytics

Warum diese Reihenfolge?
Weil euer größtes Risiko nicht FastAPI oder Streamlit ist, sondern die Frage:
**Bekommen wir überhaupt eine stabile Maske durch echte Videos?**

# 11. Qualitätskriterien

## Fachliche Qualität

* Person ist über die Sequenz konsistent freigestellt
* wenig Flackern
* keine massiven Ausreißer an Armen, Haaren, Kanten
* transparente Ausgabe funktioniert

## Technische Qualität

* reproduzierbare Jobs
* sauberer Fehlerpfad
* getrennte Verantwortlichkeiten
* Konfigurierbarkeit
* Debug-Artefakte
* Metriken und Benchmarks

## Benutzerqualität

* schneller Preview-Weg
* manuelle Korrektur möglich
* Final-Export nachvollziehbar
* klare Rückmeldung bei Fehlern

# 12. Risiken und Gegenmaßnahmen

## Risiko 1: Gesichtserkennung reicht nicht

**Problem:** Nur der Kopf wird sauber erkannt, Rest nicht.
**Gegenmaßnahme:** Gesicht nur als Hilfssignal; Box/Punkte bleiben Hauptprompt.

## Risiko 2: SAM driftet bei schwierigen Szenen

**Problem:** schnelle Bewegung, Teilverdeckung, Motion Blur.
**Gegenmaßnahme:** Re-Prompting, Keyframes, Motion-Schätzung, temporale Glättung.

## Risiko 3: Rechenzeit ist zu hoch

**Problem:** lange Laufzeiten auf Vollmaterial.
**Gegenmaßnahme:** Preview-Pipeline, reduzierte Auflösung, Keyframe-Strategie, Caching.

## Risiko 4: Transparenter Export scheitert am Zielformat

**Problem:** H.264 verliert Alpha.
**Gegenmaßnahme:** H.264 nur für Preview, Final als ProRes 4444. ([[Apple Support](https://support.apple.com/en-us/102207?utm_source=chatgpt.com)][2])

## Risiko 5: Streamlit wird chaotisch

**Problem:** ungewollte Neuberechnungen durch Reruns.
**Gegenmaßnahme:** Session State, Cache, Jobstatus strikt außerhalb der UI halten. ([[Streamlit Dokumentation](https://docs.streamlit.io/develop/api-reference/caching-and-state?utm_source=chatgpt.com)][5])

# 13. Messgrößen

Von Anfang an messen:

* Zeit pro Frame
* Zeit pro Video
* GPU-Auslastung
* RAM/VRAM-Verbrauch
* Maskenfläche pro Frame
* Zahl der manuellen Korrekturen
* Preview-Zeit vs Final-Zeit
* Fehlerhäufigkeit nach Clip-Typ

Damit könnt ihr später mit Pandas und Matplotlib echte Vergleiche fahren, statt nur nach Gefühl zu optimieren.

# 14. Minimal Viable Product

Das **MVP** ist erreicht, wenn folgende Kette funktioniert:

* kurzes Video laden
* Person auf einem Keyframe per Box markieren
* SAM propagiert die Maske
* Vorschauvideo wird erzeugt
* Finalvideo mit transparentem Hintergrund wird exportiert

Mehr braucht ihr am Anfang nicht.
Alles Weitere ist Ausbau.

# 15. Empfohlener erster Umsetzungsplan

Die ersten vier konkreten Arbeitspakete würde ich so setzen:

**Arbeitspaket 1**
Video lesen, Frames extrahieren, Keyframe wählen

**Arbeitspaket 2**
Manueller Prompt auf Keyframe, SAM 2.1 integrieren, erste Masken speichern

**Arbeitspaket 3**
Preview-Renderer bauen

**Arbeitspaket 4**
Alpha-Renderer bauen

Damit habt ihr sehr schnell einen sichtbaren End-to-End-Wert und verrennt euch nicht in Nebenschauplätzen.

# 16. Endgültige Projektentscheidung in einem Satz

**Das Projekt sollte als zweigleisige Video-Freistellungsplattform aufgebaut werden: ein schneller Preview-Pfad mit H.264 und ein qualitativ sauberer Final-Pfad mit transparentem Alpha-Export, wobei SAM 2.1 die Segmentierungsbasis bildet und OpenCV/NumPy die zeitliche Stabilisierung und Maskenveredelung übernehmen.** ([[GitHub](https://github.com/facebookresearch/sam2?utm_source=chatgpt.com)][1])

Als nächsten Schritt kann ich daraus direkt einen **technischen Umsetzungsplan mit Ordnerstruktur, Klassenliste und Milestones für Woche 1 bis 4** machen.

[1]: https://github.com/facebookresearch/sam2?utm_source=chatgpt.com "facebookresearch/sam2: The repository provides code for ..."
[2]: https://support.apple.com/en-us/102207?utm_source=chatgpt.com "About Apple ProRes"
[3]: https://docs.opencv.org/3.4/d4/dee/tutorial_optical_flow.html?utm_source=chatgpt.com "Optical Flow"
[4]: https://fastapi.tiangolo.com/features/?utm_source=chatgpt.com "Features"
[5]: https://docs.streamlit.io/develop/api-reference/caching-and-state?utm_source=chatgpt.com "Caching and state - Streamlit Docs"
