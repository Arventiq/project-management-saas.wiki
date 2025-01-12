# Datenbankarchitektur für Projektmanagement-SaaS

## 1. Benutzer (users)
Speichert Benutzerinformationen. Die Authentifizierung erfolgt über Supabase `auth.users`.

| Spalte      | Typ                      | Beschreibung                           |
|-------------|--------------------------|---------------------------------------|
| id          | UUID                     | Primärschlüssel (Supabase-Auth-ID)     |
| name        | VARCHAR(255)            | Name des Benutzers                    |
| email       | VARCHAR(255)            | E-Mail-Adresse                        |
| role        | ENUM(admin, user, manager) | Benutzerrolle                        |
| tenant_id   | UUID                     | Fremdschlüssel zu `tenants.id`        |
| created_at  | TIMESTAMP               | Erstellt am                           |
| updated_at  | TIMESTAMP               | Aktualisiert am                       |

### Indexe:
- `email` (eindeutig, schnelle Benutzerabfragen)
- `tenant_id` für Multi-Mandanten-Abfragen

---

## 2. Mandanten (tenants)
Speichert die Informationen für Multi-Mandantenfähigkeit.

| Spalte      | Typ           | Beschreibung          |
|-------------|---------------|-----------------------|
| id          | UUID          | Primärschlüssel       |
| name        | VARCHAR(255)  | Name des Mandanten    |
| created_at  | TIMESTAMP     | Erstellt am           |
| updated_at  | TIMESTAMP     | Aktualisiert am       |

---

## 3. Projekte (projects)
Speichert Projektdetails.

| Spalte      | Typ           | Beschreibung                  |
|-------------|---------------|-------------------------------|
| id          | UUID          | Primärschlüssel               |
| name        | VARCHAR(255)  | Projektname                   |
| description | TEXT          | Projektbeschreibung           |
| owner_id    | UUID          | Fremdschlüssel zu `users.id`  |
| tenant_id   | UUID          | Fremdschlüssel zu `tenants.id`|
| start_date  | DATE          | Startdatum                    |
| end_date    | DATE          | Enddatum                      |
| created_at  | TIMESTAMP     | Erstellt am                   |
| updated_at  | TIMESTAMP     | Aktualisiert am               |

### Indexe:
- `owner_id` für Benutzerprojektsuche
- `tenant_id` für Multi-Mandantenfähigkeit

---

## 4. Tasks (tasks)
Speichert Tasks innerhalb eines Projekts.

| Spalte      | Typ                      | Beschreibung                           |
|-------------|--------------------------|---------------------------------------|
| id          | UUID                     | Primärschlüssel                        |
| project_id  | UUID                     | Fremdschlüssel zu `projects.id`        |
| name        | VARCHAR(255)            | Task-Name                              |
| description | TEXT                    | Task-Beschreibung                      |
| status      | ENUM(todo, in_progress, done) | Task-Status                         |
| assignee_id | UUID                     | Fremdschlüssel zu `users.id`           |
| priority    | ENUM(low, medium, high) | Task-Priorität                         |
| start_date  | DATE                     | Startdatum                             |
| end_date    | DATE                     | Enddatum                               |
| created_at  | TIMESTAMP               | Erstellt am                            |
| updated_at  | TIMESTAMP               | Aktualisiert am                        |

### Indexe:
- `project_id` für schnelle Taskabfragen
- `assignee_id` für Ressourcenzuweisungen

---

## 5. Aktivitäten (activities)
Speichert Aktivitäten im System (z. B. Änderungen an Projekten, Tasks).

| Spalte      | Typ           | Beschreibung                  |
|-------------|---------------|-------------------------------|
| id          | UUID          | Primärschlüssel               |
| user_id     | UUID          | Fremdschlüssel zu `users.id`  |
| project_id  | UUID          | Fremdschlüssel zu `projects.id`|
| action      | TEXT          | Beschreibung der Aktion       |
| timestamp   | TIMESTAMP     | Zeitpunkt der Aktion          |

---

## 6. Ressourcenplanung (resources)
Speichert Ressourcen innerhalb von Projekten.

| Spalte      | Typ           | Beschreibung                  |
|-------------|---------------|-------------------------------|
| id          | UUID          | Primärschlüssel               |
| project_id  | UUID          | Fremdschlüssel zu `projects.id`|
| user_id     | UUID          | Fremdschlüssel zu `users.id`  |
| allocation  | FLOAT         | Prozentuale Zuweisung (z. B. 0.5 = 50%) |
| created_at  | TIMESTAMP     | Erstellt am                   |
| updated_at  | TIMESTAMP     | Aktualisiert am               |

---

## 7. Gantt-Daten (gantt_data)
Speichert Daten für die Gantt-Chart-Visualisierung.

| Spalte      | Typ           | Beschreibung                  |
|-------------|---------------|-------------------------------|
| id          | UUID          | Primärschlüssel               |
| task_id     | UUID          | Fremdschlüssel zu `tasks.id`  |
| start_date  | DATE          | Startdatum                    |
| end_date    | DATE          | Enddatum                      |
| progress    | FLOAT         | Fortschritt in Prozent (0-1)  |
| created_at  | TIMESTAMP     | Erstellt am                   |
| updated_at  | TIMESTAMP     | Aktualisiert am               |

---

## 8. Scrum-Boards (scrum_boards)
Speichert Daten für Scrum-Boards.

| Spalte      | Typ                      | Beschreibung                           |
|-------------|--------------------------|---------------------------------------|
| id          | UUID                     | Primärschlüssel                        |
| project_id  | UUID                     | Fremdschlüssel zu `projects.id`        |
| task_id     | UUID                     | Fremdschlüssel zu `tasks.id`           |
| sprint      | VARCHAR(255)            | Sprint-Name                            |
| status      | ENUM(todo, in_progress, done) | Status des Tasks                  |
| created_at  | TIMESTAMP               | Erstellt am                            |
| updated_at  | TIMESTAMP               | Aktualisiert am                        |

---

## 9. Compliance-Berichte (compliance_reports)
Speichert generierte Berichte.

| Spalte      | Typ           | Beschreibung                  |
|-------------|---------------|-------------------------------|
| id          | UUID          | Primärschlüssel               |
| project_id  | UUID          | Fremdschlüssel zu `projects.id`|
| generated_by| UUID          | Fremdschlüssel zu `users.id`  |
| report_data | JSONB         | Berichtsdaten                 |
| created_at  | TIMESTAMP     | Erstellt am                   |

---

## Zusätzliche Überlegungen

- **Multi-Mandantenfähigkeit**: Tabellen wie `projects`, `users` und `tasks` sind über `tenant_id` miteinander verknüpft.
- **Skalierbarkeit**: Die Architektur ermöglicht einfache Erweiterungen (z. B. KI-Features später in Form zusätzlicher Tabellen).
- **Aktivitäten-Log**: Die `activities`-Tabelle sorgt für eine vollständige Nachverfolgbarkeit.
