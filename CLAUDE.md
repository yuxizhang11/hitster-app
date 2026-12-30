# Repo-Karte hitster-app

Musik-Ratespiel fürs Handy (Expo, React Native, TypeScript), benutzt wird die Android-APK. Spielregeln, Spotify-Einrichtung und Ordner stehen in `README.md`, Expo-Regeln in `AGENTS.md`.

## Befehle

- `npm ci`, dann `npm run typecheck` und `npm test` (Node-Tests ohne Gerät). Start: `npx expo start`.
- Unter Windows mit `core.autocrlf=true` scheitert der Test „eingebettete Neuerungen entsprechen RELEASE_NOTES.txt“ an den Zeilenenden; mit `git clone -c core.autocrlf=false` läuft er.
- CI: `android-apk.yml` prüft und baut bei jedem PR und veröffentlicht bei Tags `v*` oder per Knopf. `crash-check.yml` startet die App im Emulator, für `main` nur von Hand (Actions → Startup crash check).

## Release

- Version in `app.json` und Abschnitt „X.Y.Z – Datum“ in `RELEASE_NOTES.txt`, dann `npm run notes`; die Version der APK kommt aus dem Tag. Regeln: Skill `release`.
- Vor jedem Release `crash-check.yml` laufen lassen: 0.7.0 stürzte beim Start ab, weil R8 die Datenbank von WorkManager umbenannt hatte (Regeln in `plugins/withProguardKeep.js`).
- Tags `v*` nie ohne Grund neu pushen: Der Workflow baut dann die APK neu und ersetzt die veröffentlichte.

## Nie ändern, sonst verlieren Nutzer Daten oder Updates

- Paketname `com.yuxizhang.hitster` und der Debug-Schlüssel aus der Expo-Vorlage, mit dem die APK signiert ist. Der SHA1 steht in `src/spotify/remote.ts` und im Spotify-Dashboard.
- Speicherschlüssel in `src/state/GameContext.tsx` (`custom-categories-v1`, `last-setup-v1`, `song-prefs-v1`) nur mit Migration.
- `REPO` in `src/update/checkUpdate.ts`: Dort sucht die installierte App nach Updates.

## Konventionen

- `android/` und `ios/` erzeugt `expo prebuild`, nie von Hand ändern.
- Repo ist öffentlich: keine Klarnamen, privaten Adressen oder Benutzerpfade; Commits nur mit Kontoname und GitHub-noreply-Adresse.
