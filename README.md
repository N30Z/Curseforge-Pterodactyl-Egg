# Curseforge (Auto-Update) — Pterodactyl Egg

Lädt ein CurseForge-Modpack automatisch anhand von Name/ID/Link (über die CurseForge-API)
oder einer direkten Server-Pack-ZIP-URL, entpackt es, setzt die EULA und erkennt das
Start-Kommando (Fabric / (Neo)Forge / `server.jar` / `startserver.sh`) automatisch neu.
Optional prüft es bei jedem Server-Start auf eine neuere Modpack-Version.

## Voraussetzungen

- Ein CurseForge-API-Key von **https://console.curseforge.com**
  (Core-API-Key für `api.curseforge.com/v1`, **nicht** die "CurseForge for Studios"-Entwickler-Console).
- Docker-Image mit passender Java-Version für das jeweilige Modpack (siehe unten).

## Variablen

| Variable | Pflicht | Beschreibung |
|---|---|---|
| `CF_MODPACK_SOURCE` | ja* | Modpack-Slug (`all-the-mods-11`), Projekt-ID (`1148445`) oder voller CurseForge-Link. |
| `CF_API_KEY` | ja* | API-Key von console.curseforge.com. |
| `CF_SERVER_PACK_URL` | nein | Manueller Override: direkter ZIP-Link zu den Server-Files. Hat Vorrang vor `CF_MODPACK_SOURCE`/`CF_API_KEY`, wenn gesetzt. |
| `AUTO_UPDATE_BOOT` | ja | `true`/`false` (Standard `false`). Bei `true` wird bei **jedem Server-Start** geprüft, ob eine neuere Modpack-Version vorliegt, und ggf. automatisch aktualisiert. |
| `SERVER_MEM` | ja | Heap-Größe für `-Xms`/`-Xmx`, z. B. `4G`. |
| `AUTO_EULA` | ja | `true`/`false` — setzt automatisch `eula=true`. |
| `JVM_FLAGS` | ja | Zusätzliche JVM-Flags (G1GC-Tuning ist vorbelegt). |

\* Entweder `CF_MODPACK_SOURCE` **+** `CF_API_KEY` setzen, **oder** nur `CF_SERVER_PACK_URL`.

## Verhalten bei Reinstall vs. Boot-Check

- **Reinstall im Panel:** läuft immer komplett durch, unabhängig von `AUTO_UPDATE_BOOT`. Lädt bei Bedarf das neueste Server-Pack.
- **Normaler Server-Start (`start.sh`):** prüft nur bei `AUTO_UPDATE_BOOT=true` auf Updates — und zwar *bevor* der Server startet. Schlägt die Prüfung fehl (z. B. CurseForge kurzzeitig nicht erreichbar), wird das **nicht** zum Fataler Fehler — der Server startet trotzdem mit dem zuletzt installierten Stand weiter.
- Ob wirklich neu heruntergeladen wird, entscheidet die zuletzt gespeicherte Server-Pack-File-ID (`/.cf-helpers/last_file_id`) — unveränderte Version = kein unnötiger Download.

## Was beim Update erhalten bleibt

Beim Sync werden folgende Pfade **nicht** überschrieben/gelöscht:
`world*`, `backups*`, `server.properties`, `whitelist.json`, `allowlist.json`, `ops.json`,
`banned-*.json`, `usercache.json`, `logs`, `.ptero*`, `start.sh`, `.cf-helpers/`.

## Interne Struktur (im Server-Volume)

```
.cf-helpers/
  jq                 # statisches jq-Binary (funktioniert auch ohne Root/apt im Runtime-Container)
  resolve.sh          # CurseForge-API: Name/ID/Link -> Mod-ID -> Server-Pack-Download-URL
  detect-start-cmd.sh # erkennt Fabric/Forge/NeoForge/server.jar automatisch
  update.sh            # Haupt-Update-Routine (Download, Entpacken, rsync, EULA, Startkommando)
  last_file_id         # zuletzt installierte CurseForge-File-ID
  startup_cmd           # aktuell aufgelöstes Start-Kommando, wird von start.sh ausgeführt
start.sh                 # statisch, liest startup_cmd und führt es aus
```

## Java-Version / Docker-Image

Manche moderne Modpacks verlangen eine neuere Java-Version als in den offiziellen
Pterodactyl-Yolks verfügbar ist. Aktuell im Egg hinterlegt:

- Java 8 / 11 / 16 / 17 / 18 / 21 — `ghcr.io/pterodactyl/yolks:java_XX`
- Java 25 — `ghcr.io/ptero-eggs/yolks:java_25` (Community-Image, da offizielles Yolk
  für Java 25 zum Zeitpunkt der Erstellung noch nicht gemerged war)

Falls ein Modpack eine noch neuere Java-Version verlangt: Fehlermeldung beim Start
(`Minecraft X.X.X requires Java YY - found Java ...`) prüfen und passendes Image in
`docker_images` ergänzen bzw. im Panel auswählen.

## Troubleshooting

**403 Forbidden, Response-Body "API Key missing or invalid":**
Falscher Key-Typ oder Key noch nicht aktiv. Prüfen, dass der Key über die
Core-API-Registrierung (nicht "CurseForge for Studios") erstellt wurde, ggf. neu
generieren und ein paar Minuten warten.

**403 Forbidden, leerer Response-Body:**
Meist ein kurzzeitiges Rate-Limit/CDN-Block seitens CurseForge (Cloudflare), kein
Problem mit dem Key selbst. Das Script versucht automatisch bis zu 4x mit steigender
Wartezeit (3s/6s/12s). Tritt es trotzdem dauerhaft auf: kurz warten und Reinstall
erneut anstoßen, oder `CF_SERVER_PACK_URL` als manuellen Fallback nutzen.

**"Kein Server-Pack-File gefunden":**
Das Modpack hat keine separate `serverPackFileId` hinterlegt (selten, aber kommt vor).
In dem Fall `CF_SERVER_PACK_URL` manuell setzen.

**Java-Versions-Fehler beim Start:**
Docker-Image des Servers im Panel auf eine passende/neuere Java-Version umstellen
(siehe Abschnitt oben), danach reicht ein normaler Neustart (kein Reinstall nötig).

**Log-Datei:**
`INSTALL.log` im Server-Root protokolliert jeden Install-/Update-Lauf (wird bei jedem
Lauf angehängt, nicht überschrieben).
