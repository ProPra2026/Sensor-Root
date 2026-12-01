# Sensor-Root

Startet den kompletten Sensor-Stack von Gruppe 2 und stellt den MQTT-Broker (EMQX).

```
Client (Simulator) → EMQX → Server → PostgreSQL
                              └→ REST + SignalR → Frontend
```

## Ordnerstruktur

```
Sensor/
├── data/             ← persistente Daten aller Services (automatisch angelegt)
├── Sensor-Root/      ← dieses Repo: compose.yml (EMQX + Includes), Regeln
├── Sensor-Server/
├── Sensor-Client/
└── Sensor-Frontend/
```

## Starten

```bash
docker compose up -d --build   # alles
docker compose up -d emqx      # nur Broker, z. B. um ein Repo einzeln zu starten
docker compose logs -f
docker compose down            # Daten bleiben in ../data
```

| Was            | Adresse                 | Login                     |
|----------------|-------------------------|---------------------------|
| Frontend       | http://localhost:4200   | –                         |
| EMQX-Dashboard | http://localhost:18083  | `admin` / `sensor_server` |

Sonst ist kein Port offen. Zurücksetzen = `../data` löschen.

Jedes Repo hat seine eigene `.env`; hier gibt es nur die EMQX-Einstellung (`.env.example`).
Regeln für die Repos: [DOCKER-RULES.md](DOCKER-RULES.md).
