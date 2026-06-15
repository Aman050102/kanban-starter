# Graph Report - .  (2026-06-15)

## Corpus Check
- Corpus is ~1,136 words - fits in a single context window. You may not need a graph.

## Summary
- 32 nodes · 33 edges · 7 communities
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 1 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Project Package Metadata|Project Package Metadata]]
- [[_COMMUNITY_TDD Move Feature Workshop|TDD Move Feature Workshop]]
- [[_COMMUNITY_Server Core & Delete Endpoint|Server Core & Delete Endpoint]]
- [[_COMMUNITY_Frontend UI Operations|Frontend UI Operations]]
- [[_COMMUNITY_Get Cards Endpoint & Test|Get Cards Endpoint & Test]]
- [[_COMMUNITY_Post Cards Endpoint & Test|Post Cards Endpoint & Test]]

## God Nodes (most connected - your core abstractions)
1. `PATCH /api/cards/:id/move Endpoint` - 6 edges
2. `cards` - 5 edges
3. `load()` - 5 edges
4. `scripts` - 3 edges
5. `GET /api/cards Endpoint` - 3 edges
6. `POST /api/cards Endpoint` - 3 edges
7. `move()` - 3 edges
8. `From Vibe Coding to Agentic Engineering Workshop` - 3 edges
9. `app` - 2 edges
10. `DELETE /api/cards/:id Endpoint` - 2 edges

## Surprising Connections (you probably didn't know these)
- `load()` --references--> `GET /api/cards Endpoint`  [EXTRACTED]
  public/index.html → server.js
- `del()` --references--> `DELETE /api/cards/:id Endpoint`  [EXTRACTED]
  public/index.html → server.js
- `move()` --references--> `PATCH /api/cards/:id/move Endpoint`  [EXTRACTED]
  public/index.html → server.js
- `Session 2 Workshop Deliverables` --references--> `PATCH /api/cards/:id/move Endpoint`  [EXTRACTED]
  README.md → server.js
- `TDD Lab Target` --rationale_for--> `PATCH /api/cards/:id/move Endpoint`  [EXTRACTED]
  README.md → server.js

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Kanban Cards API Endpoints** — server_get_api_cards, server_post_api_cards, server_delete_api_cards_id, server_patch_api_cards_id_move [EXTRACTED 1.00]
- **Kanban Client-Side Operations** — public_index_load, public_index_render, public_index_addcard, public_index_del, public_index_move [EXTRACTED 1.00]
- **TDD Lab Target Move Feature** — server_patch_api_cards_id_move, test_cards_test_patch_api_cards_id_move, readme_tdd_lab_target, public_index_move [EXTRACTED 1.00]

## Communities (7 total, 0 thin omitted)

### Community 0 - "Project Package Metadata"
Cohesion: 0.22
Nodes (8): dependencies, express, name, scripts, dev, test, type, version

### Community 1 - "TDD Move Feature Workshop"
Cohesion: 0.40
Nodes (6): Session 1 Workshop Deliverables, Session 2 Workshop Deliverables, TDD Lab Target, From Vibe Coding to Agentic Engineering Workshop, PATCH /api/cards/:id/move Endpoint, Test PATCH /api/cards/:id/move

### Community 2 - "Server Core & Delete Endpoint"
Cohesion: 0.40
Nodes (4): Dev Run Script, app, cards, DELETE /api/cards/:id Endpoint

### Community 3 - "Frontend UI Operations"
Cohesion: 0.40
Nodes (3): del(), load(), move()

### Community 4 - "Get Cards Endpoint & Test"
Cohesion: 0.67
Nodes (3): Test Run Script, GET /api/cards Endpoint, Test GET /api/cards

### Community 5 - "Post Cards Endpoint & Test"
Cohesion: 0.67
Nodes (3): addCard(), POST /api/cards Endpoint, Test POST /api/cards

## Knowledge Gaps
- **11 isolated node(s):** `name`, `version`, `type`, `dev`, `test` (+6 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cards` connect `Server Core & Delete Endpoint` to `TDD Move Feature Workshop`, `Get Cards Endpoint & Test`, `Post Cards Endpoint & Test`?**
  _High betweenness centrality (0.240) - this node is a cross-community bridge._
- **Why does `PATCH /api/cards/:id/move Endpoint` connect `TDD Move Feature Workshop` to `Server Core & Delete Endpoint`, `Frontend UI Operations`?**
  _High betweenness centrality (0.211) - this node is a cross-community bridge._
- **Why does `load()` connect `Frontend UI Operations` to `Get Cards Endpoint & Test`, `Post Cards Endpoint & Test`?**
  _High betweenness centrality (0.102) - this node is a cross-community bridge._
- **What connects `name`, `version`, `type` to the rest of the system?**
  _12 weakly-connected nodes found - possible documentation gaps or missing edges._