const express = require("express");
const cors = require("cors");
const { Low } = require("lowdb");
const { JSONFile } = require("lowdb/node");
const path = require("path");

const app = express();
app.use(cors());
app.use(express.json());

// LowDB setup
const file = path.join(__dirname, "db.json");
const adapter = new JSONFile(file);
const db = new Low(adapter);

async function initDB() {
  await db.read();
  db.data = db.data || { items: [] };
  await db.write();
}
initDB();

// Routes
const itemsRouter = require("./routes/items")(db);
app.use("/api/items", itemsRouter);

// health
app.get("/api/health", (req, res) => res.json({ status: "ok", time: Date.now() }));

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => console.log(`Backend listening on http://localhost:${PORT}`));

const express = require("express");
const { nanoid } = require("nanoid");

module.exports = (db) => {
  const router = express.Router();

  // Get all items (with optional ?q= search)
  router.get("/", async (req, res) => {
    await db.read();
    let items = db.data.items || [];
    const q = req.query.q;
    if (q) {
      const lq = q.toLowerCase();
      items = items.filter(i => (i.title || "").toLowerCase().includes(lq) || (i.description || "").toLowerCase().includes(lq));
    }
    res.json(items);
  });

  // Get single
  router.get("/:id", async (req, res) => {
    await db.read();
    const item = (db.data.items || []).find(i => i.id === req.params.id);
    if (!item) return res.status(404).json({ error: "Not found" });
    res.json(item);
  });

  // Create
  router.post("/", async (req, res) => {
    const { title, description } = req.body;
    if (!title) return res.status(400).json({ error: "title required" });
    const newItem = { id: nanoid(), title, description: description || "", createdAt: new Date().toISOString() };
    await db.read();
    db.data.items.push(newItem);
    await db.write();
    res.status(201).json(newItem);
  });

  // Update
  router.put("/:id", async (req, res) => {
    await db.read();
    const idx = (db.data.items || []).findIndex(i => i.id === req.params.id);
    if (idx === -1) return res.status(404).json({ error: "Not found" });
    const { title, description } = req.body;
    if (title !== undefined) db.data.items[idx].title = title;
    if (description !== undefined) db.data.items[idx].description = description;
    db.data.items[idx].updatedAt = new Date().toISOString();
    await db.write();
    res.json(db.data.items[idx]);
  });

  // Delete
  router.delete("/:id", async (req, res) => {
    await db.read();
    const prevLen = db.data.items.length;
    db.data.items = (db.data.items || []).filter(i => i.id !== req.params.id);
    await db.write();
    if (db.data.items.length === prevLen) return res.status(404).json({ error: "Not found" });
    res.json({ success: true });
  });

  return router;
}

{
  "name": "single-phase-frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "axios": "^1.4.0"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "@vitejs/plugin-react": "^4.0.0"
  }
}

<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1.0" />
    <title>Single Phase App - Demo</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>

import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000
  }
})


import React from "react";
import { createRoot } from "react-dom/client";
import App from "./App";
import "./styles.css";

createRoot(document.getElementById("root")).render(<App />);import React from "react";
import { createRoot } from "react-dom/client";
import App from "./App";
import "./styles.css";

createRoot(document.getElementById("root")).render(<App />);
import React, { useEffect, useState } from "react";
import ItemList from "./components/ItemList";
import ItemForm from "./components/ItemForm";
import api from "./api/api";

export default function App() {
  const [items, setItems] = useState([]);
  const [editing, setEditing] = useState(null);
  const [loading, setLoading] = useState(true);

  async function load() {
    setLoading(true);
    try {
      const res = await api.get("/items");
      setItems(res.data);
    } catch (err) {
      console.error(err);
      alert("Failed to load items");
    } finally {
      setLoading(false);
    }
  }

  useEffect(() => { load(); }, []);

  async function handleCreate(data) {
    const res = await api.post("/items", data);
    setItems(prev => [res.data, ...prev]);
  }

  async function handleUpdate(id, data) {
    const res = await api.put(`/items/${id}`, data);
    setItems(prev => prev.map(i => i.id === id ? res.data : i));
    setEditing(null);
  }

  async function handleDelete(id) {
    if (!confirm("Delete this item?")) return;
    await api.delete(`/items/${id}`);
    setItems(prev => prev.filter(i => i.id !== id));
  }

  return (
    <div style={{ padding: 20, fontFamily: "system-ui, Arial" }}>
      <h1>Single Phase App — Demo</h1>
      <p>Simple CRUD demo with REST API.</p>

      <ItemForm onCreate={handleCreate} editing={editing} onUpdate={handleUpdate} onCancel={() => setEditing(null)} />

      {loading ? <p>Loading...</p> : <ItemList items={items} onEdit={setEditing} onDelete={handleDelete} />}
    </div>
  );
}

import React from "react";

export default function ItemList({ items, onEdit, onDelete }) {
  if (!items || items.length === 0) return <p>No items yet.</p>;
  return (
    <div>
      {items.map(item => (
        <div key={item.id} style={{ padding:8, borderBottom: "1px solid #eee" }}>
          <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
            <div>
              <strong>{item.title}</strong>
              <div style={{ fontSize: 12, color: "#555" }}>{item.description}</div>
              <div style={{ fontSize: 11, color: "#999" }}>{item.createdAt ? new Date(item.createdAt).toLocaleString() : ""}</div>
            </div>
            <div>
              <button onClick={() => onEdit(item)} style={{ marginRight: 8 }}>Edit</button>
              <button onClick={() => onDelete(item.id)}>Delete</button>
            </div>
          </div>
        </div>
      ))}
    </div>
  );
}

import React, { useEffect, useState } from "react";

export default function ItemForm({ onCreate, editing, onUpdate, onCancel }) {
  const [title, setTitle] = useState("");
  const [description, setDescription] = useState("");

  useEffect(() => {
    if (editing) {
      setTitle(editing.title || "");
      setDescription(editing.description || "");
    } else {
      setTitle("");
      setDescription("");
    }
  }, [editing]);

  async function submit(e) {
    e.preventDefault();
    if (!title.trim()) return alert("Title required");
    if (editing) {
      await onUpdate(editing.id, { title, description });
    } else {
      await onCreate({ title, description });
    }
    setTitle("");
    setDescription("");
  }

  return (
    <form onSubmit={submit} style={{ marginBottom: 16 }}>
      <input value={title} onChange={e => setTitle(e.target.value)} placeholder="Title" style={{ padding:8, width: "60%" }} />
      <input value={description} onChange={e => setDescription(e.target.value)} placeholder="Description" style={{ padding:8, width: "30%", marginLeft:8 }} />
      <button type="submit" style={{ marginLeft:8 }}>{editing ? "Update" : "Create"}</button>
      {editing && <button type="button" onClick={onCancel} style={{ marginLeft:8 }}>Cancel</button>}
    </form>
  );
}


import React from "react";

export default function ItemList({ items, onEdit, onDelete }) {
  if (!items || items.length === 0) return <p>No items yet.</p>;
  return (
    <div>
      {items.map(item => (
        <div key={item.id} style={{ padding:8, borderBottom: "1px solid #eee" }}>
          <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
            <div>
              <strong>{item.title}</strong>
              <div style={{ fontSize: 12, color: "#555" }}>{item.description}</div>
              <div style={{ fontSize: 11, color: "#999" }}>{item.createdAt ? new Date(item.createdAt).toLocaleString() : ""}</div>
            </div>
            <div>
              <button onClick={() => onEdit(item)} style={{ marginRight: 8 }}>Edit</button>
              <button onClick={() => onDelete(item.id)}>Delete</button>
            </div>
          </div>
        </div>
      ))}
    </div>
  );
}

# simple node backend container
FROM node:18-alpine
WORKDIR /app
COPY backend/package*.json ./backend/
COPY backend/ ./backend/
WORKDIR /app/backend
RUN npm install --production
EXPOSE 4000
CMD ["node", "server.js"]

# Single Phase App — Demo & Documentation

## Overview
Small single-page app demonstrating a REST API and frontend CRUD operations.

## Tech
- Backend: Node.js, Express, lowdb
- Frontend: React + Vite
- Dev: nodemon, axios
- Optional: Docker

## Local setup (recommended)
1. Clone repo:
   ```bash
   git clone <your-repo-url>
   cd single-phase-app
cd backend
npm install
npm run dev    # uses nodemon; or `npm start`

cd ../frontend
npm install
npm run dev

---

# 7) API Documentation (concise, suitable to include in project submission)

**GET /api/items**
- Returns: `200` array of items: `[{ id, title, description, createdAt, updatedAt? }]`.

**GET /api/items/:id**
- Returns `200` item or `404`.

**POST /api/items**
- Body: `{ title: string, description?: string }`
- Returns: `201` created item, 400 if no title.

**PUT /api/items/:id**
- Body: `{ title?: string, description?: string }`
- Returns: `200` updated item.

**DELETE /api/items/:id**
- Returns: `200` `{ success: true }` or `404`.

Include examples in README using `curl`:
```bash
curl -X POST http://localhost:4000/api/items -H "Content-Type: application/json" -d '{"title":"Task 1","description":"Demo"}'
