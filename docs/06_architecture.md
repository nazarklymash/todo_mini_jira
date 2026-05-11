# 6. Wstępna architektura systemu

- **Frontend:** React + TypeScript, komponenty funkcyjne, stan: Zustand/Redux (opcjonalnie), style: Tailwind lub CSS-in-JS.
- **Backend:** Node.js + Express (TypeScript) lub Fastify. (Preferowane: Node.js+Express).
- **Baza danych:** PostgreSQL. Migracje: Prisma lub TypeORM.
- **Autoryzacja:** JWT + refresh tokens, bcrypt do haseł.
- **Cache/Queue (opcjonalnie):** Redis.
- **Deployment:** Docker, Docker Compose; CI: GitHub Actions.
- **Bezpieczeństwo:** HTTPS, walidacja wejścia, rate-limiting.

Prosty diagram (Mermaid):

```mermaid
graph LR
  UI[Frontend (React)] --> API[Backend (Node/Express)]
  API --> DB[PostgreSQL]
  API --> Cache[Redis (opcjonalnie)]
```
