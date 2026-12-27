# Kartenbau & Hosting über GitHub Actions + GitHub Releases (0 €)

## 1. Öffentliches Karten-Repository anlegen
Lege auf GitHub ein **öffentliches** Repository an (z. B. `DeliveryRouteNavigator-Maps`).
Dein App-Repository (`DeliveryRouteNavigator`) kann dabei privat bleiben.

Kopiere folgende Dateien in das Karten-Repository:
- `tools/map_server/github_workflows/build-generator.yml` → `.github/workflows/build-generator.yml`
- `tools/map_server/github_workflows/build-maps.yml` → `.github/workflows/build-maps.yml`
- `tools/map_server/publish_map_build.py` → `publish_map_build.py` (ins Root des Karten-Repos)

Ersetze in beiden Workflow-Dateien `YOUR_GITHUB_USER/DeliveryRouteNavigator-SDK` durch deinen GitHub-Nutzernamen/Repo-Namen.

*(Falls `DeliveryRouteNavigator-SDK` privat ist: Erzeuge unter GitHub → Settings → Developer settings → Fine-grained tokens einen Token mit `Contents: Read` für das SDK-Repo und hinterlege ihn im Karten-Repo unter Settings → Secrets → Actions als `SDK_READ_TOKEN`.)*

## 2. Einmalig `generator_tool` bauen
Starte im Karten-Repo unter **Actions → Build generator_tool binary → Run workflow**.
Das dauert einmalig ca. 20–40 Minuten und erzeugt ein Pre-Release `generator-tool` mit den fertigen Linux-Binaries. Solange dein SDK-Stand unverändert bleibt, muss dieser Schritt nicht wiederholt werden.

## 3. Karten generieren & als GitHub Release veröffentlichen
Starte **Actions → Build and publish OrganicMaps MWM release → Run workflow**:
- **Zum ersten Testen (Standardwerte):** `baden-wuerttemberg-latest.osm.pbf` mit `Germany_Baden-Wurttemberg_*`
- **Für ganz DACH:**
  - `planet_url`: `https://download.geofabrik.de/europe/dach-latest.osm.pbf`
  - `countries`: `Germany_*, Austria_*, Switzerland_*`

Der Workflow veröffentlicht automatisch ein GitHub Release `maps-<YYMMDD>` mit allen `.mwm`-Dateien (Leerzeichen bereits durch `.` ersetzt), `countries.json` und `available_maps.json` und löscht ältere `maps-*`-Releases automatisch (Standard: behält die letzten 2).

## 4. In der App verwenden
1. Lade `countries.json` aus dem erzeugten GitHub Release `maps-<YYMMDD>` herunter und ersetze damit `app/src/main/assets/countries.json` in `DeliveryRouteNavigator` (danach App neu bauen).
2. Trage in der App unter **Einstellungen → Karten-Download-Server** folgende URL ein:
   ```text
   https://github.com/<DEIN_USER>/<DEIN_MAPS_REPO>/releases/download/
   ```
3. Öffne **Karten herunterladen → `+`**:
   - Die App lädt automatisch `.../releases/download/maps-<YYMMDD>/available_maps.json` (zeigt nur die im Release vorhandenen Regionen).
   - Beim Download einer Region übersetzt das SDK die URL automatisch auf `.../releases/download/maps-<YYMMDD>/<Region.Mit.Punkten>.mwm` und folgt dem `302`-Redirect zu `objects.githubusercontent.com`.
