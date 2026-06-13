# Abo-Tracker – Projektkontext für Claude Code

## Was ist das?
Eine PWA (Progressive Web App) zum Tracken von Abonnements. Läuft im Browser, kann auf Android als App installiert werden ("Zum Startbildschirm hinzufügen"). Kein Build-Tool, kein Framework – reines HTML/CSS/JS in einer einzigen Datei.

## Stack
- **Frontend:** Vanilla HTML/CSS/JS, alles in `index.html`
- **Backend:** Supabase (Auth + PostgreSQL)
- **Hosting:** GitHub Pages
- **PWA:** `manifest.json` + zwei Icons (`icon-192.png`, `icon-512.png`)

## Dateistruktur
```
abo-tracker/
├── index.html        ← gesamte App (Auth, UI, Logik)
├── manifest.json     ← PWA-Manifest
├── icon-192.png      ← App-Icon
├── icon-512.png      ← App-Icon (groß)
└── CONTEXT.md        ← diese Datei
```

## Supabase-Setup
- Tabelle: `abos`
- Row Level Security aktiv: jeder User sieht nur seine eigenen Abos
- Auth: E-Mail + Passwort (Supabase built-in)
- Supabase URL und Anon Key sind in `index.html` direkt eingetragen (Zeilen mit `SUPABASE_URL` / `SUPABASE_ANON_KEY`)

### Tabellenschema
```sql
create table abos (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  name text not null,
  amount numeric not null,
  currency text default 'EUR',        -- 'EUR' oder 'USD'
  cycle text default 'monthly',       -- 'weekly' | 'monthly' | 'quarterly' | 'yearly'
  status text default 'active',       -- 'active' | 'cancelled'
  start_date date,
  end_date date,
  tags text[] default '{}',
  created_at timestamptz default now()
);
```

## Features (aktueller Stand)
- Login / Registrierung per E-Mail + Passwort
- Abos anlegen, bearbeiten, löschen
- Zahlungsrhythmen: wöchentlich, monatlich, quartalsweise, jährlich
- Währungen: EUR und USD (USD wird zu EUR umgerechnet mit festem Kurs 1.08)
- Jahreskosten werden automatisch berechnet
- Status: aktiv / gekündigt (direkt umschaltbar)
- Restlaufzeit in Tagen (basiert auf `end_date`)
- Tags (kommagetrennt, als Filter nutzbar)
- Filter: Alle / Aktiv / Gekündigt / nach Tag
- Sortierung: A–Z, Kosten auf/ab, Fälligkeit
- Summary oben: Jahreskosten €, Monatlich €, Anzahl aktiv/gekündigt
- Toast-Meldungen für Aktionen
- Dark-Mode-Design (schwarz + Akzentgrün #c8f060)

## Design-Entscheidungen
- Kein CSS-Framework, keine externen UI-Libs
- Schriften: DM Mono (Zahlen/Labels) + DM Sans (Fließtext) via Google Fonts
- Farben: `--bg: #0f0f0f`, `--accent: #c8f060`, `--surface: #181818`
- Mobile-first, max-width 480px, Bottom-Sheet-Modal
- FAB (Floating Action Button) zum Hinzufügen

## Bekannte Einschränkungen / nächste mögliche Schritte
- EUR/USD-Kurs ist hartcodiert (1.08) – könnte per API aktualisiert werden
- Kein Offline-Support (kein Service Worker)
- Kein Export (CSV/PDF)
- Keine Push-Notifications für ablaufende Abos
- Kein Passwort-Reset-Flow im UI (Supabase macht es per E-Mail, aber kein dedizierter Screen)

## Wichtige Konventionen
- Alles bleibt in `index.html` – keine Aufteilung in separate JS/CSS-Dateien, solange der Umfang überschaubar ist
- Supabase-Calls immer mit `await` und Error-Handling
- Kein `alert()` außer für Lösch-Bestätigung – stattdessen Toast
- Feldnamen in der DB: snake_case (`start_date`, `end_date`, `user_id`)
- Feldnamen im JS: camelCase intern, snake_case beim Supabase-Record-Objekt
