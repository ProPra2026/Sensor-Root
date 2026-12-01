# Docker-Regeln für die Sensor-Repos

Ziel: Jedes Repo startet allein (`docker compose up -d` im Repo) **und** wird ohne Anpassung
von `Sensor-Root/compose.yml` per `include` eingebunden. Alle Repos liegen nebeneinander.

1. **`compose.yml` + `Dockerfile`** im Repo-Wurzelordner. Kein `version:`, kein `name:`.
2. **Gemeinsames Netz:** jede Compose endet mit
   ```yaml
   networks:
     default:
       name: sensor
   ```
   Services finden sich über den Namen: `emqx:1883` (Geräte), `emqx:1884` (Server),
   `postgres:5432`, `server:8080`.
3. **Broker kommt aus dem Root.** EMQX steht nur in `Sensor-Root/compose.yml`.
   Einzelstart eines Repos: vorher im Root `docker compose up -d emqx`.
4. **Nach außen nur zwei Ports:** Frontend (`4200`) und EMQX-Dashboard (`18083`).
5. **Daten in echten Ordnern**, nie in Docker-Volumes: `- ../data/<service>:/pfad`.
   Damit landet alles in `Sensor/data/<service>`. Container laufen als root, also keine
   UID-/chown-Klimmzüge.
6. **Jedes Repo hat seine eigene `.env`** (Vorlage `.env.example`, eingecheckt; `.env` nie).
   Es gibt keine globale `.env`. Variablen in der Compose immer mit Default (`${VAR:-default}`).
7. **Namen:** Service-Namen eindeutig über alle Repos, `container_name: sensor-<service>`,
   eigene Images `sensor-<service>:local`, Fremd-Images mit fester Version.
