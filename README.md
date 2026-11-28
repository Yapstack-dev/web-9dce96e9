# web

A Kanban task board (To Do, In Progress, Done). Add tasks, drag cards or use buttons to move them, tick to complete, and delete.

## Run

```
API_URL=http://localhost:4000 npm start
```

- `PORT` defaults to 3000.
- `API_URL` is the base URL of the tasks API; requests to `/api/*` are forwarded to it with the `/api` prefix removed.
- `GET /health` returns `{"ok":true}`.
