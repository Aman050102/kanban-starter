---
name: kanban-review
description: "Instructions to review, test, and implement the PATCH move endpoint for the Bun + Express Kanban board."
---

# Kanban Review Skill

This skill provides step-by-step instructions to verify, review, and complete the Kanban board project.

## Steps

### Step 1: Environment & Dependency Verification
Ensure Bun is installed, and install project dependencies using Bun (do not use npm).
```bash
bun install
```

### Step 2: Running the Server
Run the development server in the background:
```bash
bun run dev
```
Verify the server starts and listens on `http://localhost:3000`.

### Step 3: Running Tests
Verify current test results. By default, there should be 2 passes and 1 failure:
```bash
bun test
```
The failing test is `PATCH /api/cards/:id/move moves card to target column`.

### Step 4: Code Review & Missing Feature Implementation
Review [server.js](file:///Users/mac/kanban-starter-main/server.js) and implement the missing `PATCH /api/cards/:id/move` endpoint:
- Route: `PATCH /api/cards/:id/move`
- Request Body: `{ "column": "todo" | "in-progress" | "done" }`
- Response: Updated card object with `200` status code, or `{ error: "not found" }` with `404` status code if the card ID does not exist.

### Step 5: Verification & Checkpoint
1. Run `bun test` again to verify all 3 tests pass.
2. Visit `http://localhost:3000` to interactively verify the drag/move behavior.
3. Commit the implementation and update GEMINI.md.
