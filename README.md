# spojeuk-server (`spoje-feed`)

Server pro [Spoje UK](https://github.com/Vasik96/spojeuk) (Android appka) a [web](https://github.com/Vasik96/spojeuk-web): průběžně stahuje polohy vozidel z více zdrojů, slučuje je do jednoho seznamu a drží poslední známé polohy, když zdroj na chvíli vozidlo vynechá.

Zdroje poloh občas na desítky sekund až minuty vynechají vozidla, hlavně MHD. Appka neběží celý den, takže si výpadek nemá jak pamatovat. Server ano: vozidlo, které ze zdroje zmizelo, vrací dál s poslední polohou (MHD až 5 min, ostatní 3 min) a u každého posílá stáří polohy.

Rust, bez async runtime (pár vláken, blokující I/O). Stav se ukládá na disk a přežije restart.

## Zdroje

| Zdroj | Co dává | Zapnutí |
|---|---|---|
| DÚK (`tabule.portabo.cz`, GetTraffic) | autobusy a vlaky Dopravy Ústeckého kraje | vždy |
| DPMÚL | MHD Ústí nad Labem (trolejbusy, autobusy) přes samostatný adaptér | `DPMUL_URL` |
| SŽ | vlaky z mapy Správy železnic | výchozí zapnuto (`SZ=0` vypne) |
| DPMD | MHD Děčín | výchozí zapnuto (`DPMD=0`) |
| IDOL | Liberecký kraj, autobusy a vlaky | výchozí zapnuto (`IDOL=0`) |
| DPKV | MHD Karlovy Vary | výchozí zapnuto (`DPKV=0`) |
| PMDP | MHD Plzeň (SignalR) | výchozí zapnuto (`PMDP=0`) |
| PID (Golemio) | všechny druhy dopravy PID včetně vlaků | `GOLEMIO_API_KEY` |

Vlaky z více zdrojů (SŽ, DÚK, PID, IDOL) se slučují podle čísla vlaku. Podrobnosti ke každému zdroji jsou v hlavičce `src/main.rs` a v jeho modulu (`src/sz.rs`, `src/pid.rs`, …).

## Endpointy

| Endpoint | Co vrací |
|---|---|
| `GET /api/vehicles` | všechna vozidla sloučená ze zdrojů (nejčerstvější poloha), tohle čte appka i web |
| `GET /api/` | přehled API |
| `GET /api/raw/duk`, `/dpmul`, `/sz`, `/dpmd`, `/idol`, `/dpkv`, `/pmdp`, `/pid` | jednotlivé zdroje (PID už rozebraný) |
| `GET /api/trip/pmdp?conn=…` | detail spoje PMDP |
| `GET /api/health`, `GET /health` | stav serveru a zdrojů |
| `GET /duk/traffic`, `GET /dpmul/traffic` | původní formát (kvůli starším verzím appky) |

Omezení počtu dotazů: kyblík žetonů na IP klienta, výchozí 30 dotazů/min s rezervou 10. Nad limit server vrací `429` s `Retry-After`. `/health` se neomezuje.

## Spuštění

```bash
cargo build --release
./target/release/spoje-feed
```

Konfigurace se čte jen z proměnných prostředí, soubor `.env` server sám nenačítá. Použij třeba `EnvironmentFile=` v systemd, `env_file` v Docker Compose, nebo `set -a; . ./.env; set +a` v shellu. Příklad je v `env.example`.

Před server patří reverzní proxy s HTTPS (např. Caddy), Android nešifrované HTTP blokuje. Za proxy na stejném stroji (`BIND=127.0.0.1`) se adresa klienta pro rate limit bere z `X-Forwarded-For`.

### Hlavní proměnné

| Proměnná | Výchozí | Význam |
|---|---|---|
| `BIND`, `PORT` | `127.0.0.1`, `8787` | kde poslouchat |
| `STATE_FILE` | `/var/lib/spoje-feed/state.json` | uložený stav (přežije restart) |
| `UPSTREAM_URL` | GetTraffic DÚK | zdroj DÚK |
| `POLL_S` | `10` | jak často stahovat DÚK (s) |
| `HOLD_MHD_S`, `HOLD_OTHER_S` | `300`, `180` | jak dlouho držet zmizelé MHD / ostatní vozidla (s) |
| `DPMUL_URL`, `DPMUL_API_KEY` | – | adaptér DPMÚL a jeho klíč (posílá se jako `Authorization: Bearer`) |
| `GOLEMIO_API_KEY` | – | klíč Golemio pro PID |
| `SZ_BOX`, `PID_BOX` | okolí Ústeckého kraje / Prahy | výřez `lat_min,lng_min,lat_max,lng_max` pro vlaky SŽ a vozidla PID |
| `SZ`, `DPMD`, `IDOL`, `DPKV`, `PMDP`, `PID` | `1` | `0` = zdroj vypnout |
| `*_POLL_S`, `*_HOLD_S` | `10`, `120` | interval stahování a držení u jednotlivých zdrojů |
| `RATE_PER_MIN`, `RATE_BURST` | `30`, `10` | omezení dotazů na klienta |
| `TRUST_PROXY` | `1` při `BIND=127.0.0.1`, jinak `0` | počet proxy před serverem (pro `X-Forwarded-For`) |
| `RATE_EXEMPT` | – | IP bez omezení, oddělené čárkou (např. vlastní webový server) |
| `CHRISTMAS_VEHICLES` | – | evidenční čísla vánočních vozů DPMÚL, oddělená čárkou |

Klíče (`DPMUL_API_KEY`, `GOLEMIO_API_KEY`) se nelogují. Do gitu nepatří, `.env` je v `.gitignore`.

## Licence

[MIT](LICENSE)
