# Cloud Agent

Minimal task-tracker app for validating Cloud Agent development environments.

## Development

```bash
./scripts/cloud-agent-install.sh
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## API

- `GET /api/health` — health check
- `GET /api/tasks` — list tasks
- `POST /api/tasks` — create a task (`{ "title": "..." }`)
- `PATCH /api/tasks/:id` — update a task (`{ "completed": true }`)
