# kanban-starter - Agent Rules
## Stack
- Runtime: Bun (not npm/node)
- Server: Express.js
- Port: 3000
## Rules
- NEVER use npm. Use bun only.
- ALWAYS run `bun test` before claiming done.
- Preserve original code logic unless asked.
## Build Commands
- Install: `bun install`
- Run: `bun run dev`
- Test: `bun test`

## Project Architecture & Graph Summary
Derived from [GRAPH_REPORT.md](file:///Users/mac/kanban-starter-main/graphify-out/GRAPH_REPORT.md):

### Core Components
- **Server**: [server.js](file:///Users/mac/kanban-starter-main/server.js) (Express app on port 3000, managing an in-memory card store).
- **Frontend**: [index.html](file:///Users/mac/kanban-starter-main/public/index.html) (Vanilla HTML/CSS/JS frontend).
- **Tests**: [cards.test.js](file:///Users/mac/kanban-starter-main/test/cards.test.js) (Bun tests verifying the endpoints).

### Key Abstractions (God Nodes)
1. `PATCH /api/cards/:id/move` - Endpoint to move cards between columns (Lab Target).
2. `cards` - In-memory array storing the cards.
3. `load()` - Frontend function to fetch and reload all cards.
4. `GET /api/cards` - Endpoint to fetch all cards.
5. `POST /api/cards` - Endpoint to create a card.
6. `DELETE /api/cards/:id` - Endpoint to delete a card.

### API Specifications
- `GET /api/cards` - Returns all cards.
- `POST /api/cards` - Body: `{ "title": "..." }`, creates a card in the "todo" column.
- `DELETE /api/cards/:id` - Deletes a card.
- `PATCH /api/cards/:id/move` - Body: `{ "column": "todo" | "in-progress" | "done" }`, moves the card.
