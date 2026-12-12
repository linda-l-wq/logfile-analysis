# Logfile- & Sitemap-Analyse (Google Colab)

Wertet Server-Logfiles aus, erkennt Bots und KI-Crawler, vergleicht URLs mit einer XML-Sitemap und erstellt einen Excel-Report (`Screaming_Frog_Complete_Report.xlsx`).

## Was das Skript macht
- **Upload & Entpacken:** Öffnet in Colab ein Upload-Fenster, legt Dateien in `entpackte_logs` ab und entpackt `.zip`-Dateien automatisch.
- **Filtern:** Ignoriert statische Dateien (Bilder, CSS, JS, PDFs usw.) und Systempfade wie `/wp-admin` oder `/feed`.
- **Bot- & KI-Erkennung:** Sortiert Zugriffe nach KI-Crawlern (z. B. OpenAI, Anthropic, Perplexity, Google Gemini), Suchmaschinen, SEO-Tools und Menschen.
- **Sitemap-Vergleich:** Lädt die Sitemap und zeigt URLs, die im Log keinen Bot-Hit hatten.
- **Excel-Export:** Speichert 6 Tabellenblätter mit Autofilter und Design.

## Tabellenblätter im Report
- `1_Overview_Dashboard`: Überblick über Sitemap-URLs, Hits, KI-Crawler und Zeitraum
- `2_UNGECRAWLTE_SEITEN`: Sitemap-URLs ohne Bot-Zugriff
- `3_Gecrawlte_Seiten`: Hits, erster/letzter Crawl, Statuscodes und Bots pro URL
- `4_Crawl_Verlauf_Datum`: Hits nach Tag, Bot und Statuscode
- `5_Content_Fehler_3xx_4xx_5xx`: Aufrufe ab Status `300` mit Referrer und User-Agent
- `6_Raw_Content_Logs`: Gefilterte Rohdaten (max. 10.000 Zeilen)

## So nutzt du es
1. Oben bei `SITEMAP_URL` deine Sitemap eintragen.
2. Bei Bedarf `IGNORED_EXTENSIONS` und `IGNORED_PATHS` anpassen.
3. Skript in Google Colab starten, Log-Dateien (`.log`, `.txt`, `.gz`, `.zip`) hochladen und auf den Excel-Download warten.
