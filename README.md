# Soundfach

Deine TikTok-Sounds an einem Ort: speichern, in Playlists ordnen und direkt auf der Seite abspielen.

## So kommt die Website online (GitHub Pages, kostenlos)

1. Auf [github.com](https://github.com) anmelden (oder kostenlos registrieren).
2. Oben rechts auf **+** → **New repository**.
   - Name: `soundfach`
   - Sichtbarkeit: **Public** (für kostenloses GitHub Pages nötig)
   - **Create repository** klicken.
3. Auf der neuen Seite den Link **uploading an existing file** anklicken.
4. Diese drei Dateien hineinziehen: `index.html`, `manifest.webmanifest`, `icon.svg`
   (diese README kannst du mit hochladen, musst du aber nicht).
   Unten auf **Commit changes** klicken.
5. Im Repository oben auf **Settings** → links **Pages**.
   - Bei **Source**: **Deploy from a branch**
   - Bei **Branch**: `main` und `/ (root)` wählen → **Save**.
6. Ein bis zwei Minuten warten. Oben auf der Pages-Seite erscheint dann der Link:
   `https://DEIN-BENUTZERNAME.github.io/soundfach/`

Auf dem Handy kannst du die Seite danach über **Teilen → Zum Home-Bildschirm** wie eine App ablegen.

## So spielt ein Sound direkt ab

Soundfach nutzt den **offiziellen TikTok-Player** zum Einbetten. Den bietet TikTok nur für Videos an,
nicht für einzelne Sounds. Deshalb wird jeder Sound mit einem Video verknüpft, in dem er läuft:

1. In TikTok den Sound öffnen und ein Video wählen, das ihn verwendet.
2. **Teilen → Link kopieren**.
3. In Soundfach einfügen und den Namen des Sounds eintragen.

Reine Sound-Links (`…/music/…`) werden gespeichert. Abspielen lassen sie sich erst, wenn du ein Video verknüpfst
(Sound antippen → „Video zum Abspielen“).

## Gut zu wissen

- Deine Sounds und Playlists werden nur in deinem Browser gespeichert (localStorage). Am Handy und am
  Computer hast du also getrennte Bibliotheken. Wenn du die Browserdaten löschst, sind sie weg.
- Kurzlinks (`vm.tiktok.com/…`) werden über TikToks öffentliche oEmbed-Schnittstelle aufgelöst.
  Klappt das nicht, öffne den Kurzlink im Browser und kopiere den langen Link mit `/video/`.
- Manche Videos erlauben kein Einbetten; dann bietet Soundfach „Auf TikTok öffnen“ an.
- TikTok-Audio wird nicht heruntergeladen. Eine Verbindung zum TikTok-Konto gibt es nicht, weil TikTok
  keine Schnittstelle für gespeicherte Sounds anbietet.
- Die Seite nimmt Links auch über die Adresse an (`…/soundfach/?url=TIKTOK-LINK`). Das ist die Grundlage,
  um später „Teilen an Soundfach“ in einer installierbaren App zu ermöglichen.
