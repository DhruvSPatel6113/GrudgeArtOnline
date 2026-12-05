# Grudge Art Online (`MonarchServer` Backend)

> **Repository Scope Note:** This branch (`MonarchServer`) contains **five standalone Python backend servers** (`ai_chat.py`, `level_manager.py`, `ai_server.py`, `npc_server.py`, and `story_server.py`) built with **Backboard.io** and **OpenAI GPT-4o** for a Unity game client. An earlier version of this README referenced `app.py`, `app_basic.py`, `first-message.py`, `threads_db.json`, `templates/index.html`, `/status`, and a global anger/ban-hammer system—**none of those files or endpoints exist in the current repository**. Everything documented below reflects only the files actually present in this codebase.

---

## 1. Project Overview (Non-Technical)

**Grudge Art Online** is a dark-fantasy / anime-inspired RPG backend where game characters and progression systems are powered by AI with **persistent memory**.

Instead of relying on static, pre-written dialogue trees or a traditional SQL database for player level tracking, the backend uses **Backboard.io** Assistants and Threads:

- **Real-Time AI Enemy / Boss Dialogue (`ai_chat.py`):** A Unity game client connects over a live WebSocket (`ws://0.0.0.0:8765`) and speaks with an `"Unity Enemy"` AI persona (*"You are an angry anime boss. You speak in short, threatening bursts."*). Responses stream word-by-word in real time so the game UI can display text as it is generated. Each new connection starts a fresh conversation thread so restarting the game resets the boss encounter.
- **AI-Tracked Persistent Player Level (`level_manager.py`):** A separate WebSocket server (`ws://0.0.0.0:2027`) acts as a Solo Leveling-style **System / Level Manager** (`"Level Manager"`). It tracks the player's current level starting at `1`, increments it on `LEVEL_UP`, reports it on `GET_LEVEL`, and resets it on `RESET_LEVEL`. Rather than storing the level number locally, it stores the **Backboard thread ID** in a local text file (`save_game.txt`) so the AI remembers the player's level across server restarts.
- **Three Minimal Flask HTTP Prototypes (`ai_server.py`, `npc_server.py`, `story_server.py`):** Smaller proof-of-concept HTTP servers on port `5000` demonstrating one-off NPC chat (`/chat`), persistent cross-session sci-fi FPS NPC memory (`/talk`), and story generation (`/story`).

### Typical Player / Game Loop Workflow

1. **Start the Backend Servers:** Launch `ai_chat.py` (port `8765`) and/or `level_manager.py` (port `2027`) with a valid `BACKBOARD_API_KEY` in `.env`.
2. **Connect from Unity:**
   - The Unity client connects to port `2027` and sends `GET_LEVEL` to resume the saved level from `save_game.txt` (or starts at `1` if no save exists).
   - As the player progresses, Unity sends `LEVEL_UP` (increments level) or `RESET_LEVEL` (creates a new Backboard thread and resets to `1`).
   - During combat or encounters, Unity connects to port `8765`, sends player dialogue/actions, and streams the angry anime boss's reply until the `[END]` marker arrives.

---

## 2. Tech Stack & Dependencies

> **Note:** There is no `requirements.txt`, `pyproject.toml`, `package.json`, or `.env.example` in this repository. All dependencies below are derived directly from `import` statements and inline comments in the `.py` files.

| Layer | Package / Service | Usage in Codebase |
|---|---|---|
| **Language** | Python 3.x | Async/await + synchronous Flask prototypes (no version pinned in repo) |
| **AI Memory & Orchestration** | `backboard-sdk` (`from backboard import BackboardClient`) | Creates Assistants, creates/reuses Threads, streams or runs messages |
| **LLM** | OpenAI `gpt-4o` (via `llm_provider="openai"`, `model_name="gpt-4o"`) | Powers `ai_chat.py`, `level_manager.py`, `ai_server.py`, `story_server.py` |
| **WebSocket Transport** | `websockets` | Real-time streaming servers in `ai_chat.py` (port `8765`) and `level_manager.py` (port `2027`) |
| **HTTP Transport** | `flask` | REST prototype servers in `ai_server.py`, `npc_server.py`, `story_server.py` (port `5000`) |
| **Environment Config** | `python-dotenv` (`load_dotenv`) | Loads `BACKBOARD_API_KEY` from `.env` in `ai_chat.py` and `level_manager.py` |
| **Async Runtime** | `asyncio` (Python stdlib) | Event loop for WebSocket servers and `asyncio.run(...)` inside Flask routes |
| **Persistence** | Local file (`save_game.txt`) | Stores the active Backboard `thread_id` UUID string for `level_manager.py` |

---

## 3. System Architecture & Data Flow

The repository is structured as **independent server scripts** rather than a single monolithic app. Each script initializes its own `BackboardClient` and exposes either a WebSocket endpoint (for Unity streaming) or a Flask HTTP endpoint.

```mermaid
flowchart LR
    Unity["Unity Client"] -->|"WebSocket :8765 (stream + [END])"| AIChat["ai_chat.py"]
    Unity -->|"WebSocket :2027 (GET_LEVEL / LEVEL_UP / RESET_LEVEL)"| LevelMgr["level_manager.py"]
    HTTPClient["HTTP / REST Client"] -->|"POST /chat :5000"| AIServer["ai_server.py"]
    HTTPClient -->|"POST /talk :5000"| NPCServer["npc_server.py"]
    HTTPClient -->|"GET /story :5000"| StoryServer["story_server.py"]

    LevelMgr <-->|"read/write thread_id"| SaveFile["save_game.txt"]

    AIChat -->|"BackboardClient (gpt-4o, fresh thread)"| Backboard["Backboard.io API"]
    LevelMgr -->|"BackboardClient (gpt-4o, saved thread)"| Backboard
    AIServer -->|"BackboardClient (gpt-4o, new thread/req)"| Backboard
    NPCServer -->|"BackboardClient (single startup thread)"| Backboard
    StoryServer -->|"BackboardClient (gpt-4o, new thread/req)"| Backboard
```

### Key Architectural Behaviors

1. **WebSocket Framing (`[END]`):** Both `ai_chat.py` and `level_manager.py` stream `content_streaming` chunks over WebSockets as they arrive from `client.add_message(..., stream=True)`, then send a literal `"[END]"` text frame so the Unity client knows the turn is complete.
2. **Thread Lifecycle Differences:**
   - `ai_chat.py`: Creates **one global Assistant** (`"Unity Enemy"`) at startup and a **fresh Thread per WebSocket connection** (memory resets on reconnect).
   - `level_manager.py`: Creates **one global Assistant** (`"Level Manager"`) at startup and **reuses a single persisted Thread** loaded from `save_game.txt` (until `RESET_LEVEL` replaces it with a new thread).
   - `ai_server.py` & `story_server.py`: Create a **new Assistant and Thread on every HTTP request** (stateless).
   - `npc_server.py`: Creates **one Assistant and one Thread at module import/startup** via `asyncio.run(setup())` and reuses that `thread_id` across all `POST /talk` requests.

---

## 4. Complete Codebase Map (File-by-File Reference)

```text
GrudgeArtOnline/
├── ai_chat.py         # WebSocket server (:8765) — streaming "Unity Enemy" boss dialogue
├── level_manager.py   # WebSocket server (:2027) — persistent level save system via save_game.txt
├── ai_server.py       # Flask prototype (:5000) — POST /chat (stateless per-request NPC)
├── npc_server.py      # Flask prototype (:5000) — POST /talk (shared startup thread NPC)
├── story_server.py    # Flask prototype (:5000) — GET /story (hardcoded robot story prompt)
└── README.md          # Project documentation (this file)
```

### 4.1 `ai_chat.py` — Streaming Boss WebSocket Server

- **Transport:** WebSocket on `0.0.0.0:8765`
- **Env:** Requires `BACKBOARD_API_KEY` in `.env` (raises `Exception("BACKBOARD_API_KEY not found in .env")` if missing).
- **Globals:**
  - `client`: `BackboardClient(api_key=API_KEY)`
  - `assistant_id`: `None` (populated by `setup_global_assistant()`)
- **Functions:**
  - `async setup_global_assistant()`: Calls `client.create_assistant(name="Unity Enemy", system_prompt="You are an angry anime boss. You speak in short, threatening bursts.")` and sets `assistant_id`.
  - `async handler(websocket)`:
    - Calls `client.create_thread(assistant_id)` once per client connection.
    - Loops `async for message in websocket:`.
    - Calls `client.add_message(thread_id=thread_id, content=message, llm_provider="openai", model_name="gpt-4o", stream=True)`.
    - For each chunk where `chunk.get("type") == "content_streaming"`, sends non-empty `chunk.get("content", "")` over `websocket.send(content)`.
    - Sends `await websocket.send("[END]")` after each response completes.
    - Catches `websockets.exceptions.ConnectionClosed` and general `Exception`.
  - `async main()`: Awaits `setup_global_assistant()`, starts `websockets.serve(handler, "0.0.0.0", 8765)`, and awaits `asyncio.Future()`.

### 4.2 `level_manager.py` — Persistent Level Save WebSocket Server

- **Transport:** WebSocket on `0.0.0.0:2027`
- **Env & Files:** Requires `BACKBOARD_API_KEY` in `.env`; reads/writes `SAVE_FILE = "save_game.txt"` in the working directory.
- **Globals:**
  - `client`: `BackboardClient(api_key=API_KEY)`
  - `SAVE_FILE = "save_game.txt"`
  - `assistant_id = None`
  - `current_thread_id = None`
- **Functions:**
  - `async setup_level_assistant()`: Creates Assistant `"Level Manager"` with system prompt instructing it to start the player at Level `1`, respond with only the number on `GET_LEVEL`, and increment by `1` and respond with only the new number on `LEVEL_UP`.
  - `load_saved_thread()`: Returns stripped contents of `save_game.txt` if it exists, else `None`.
  - `save_thread(tid)`: Writes `str(tid)` to `save_game.txt`.
  - `async handler(websocket)`:
    - On first connection when `current_thread_id is None`, loads `save_game.txt` or creates a new thread and saves it.
    - Supported WebSocket text commands:
      - `RESET_LEVEL`: Creates a new thread (`client.create_thread(assistant_id)`), overwrites `save_game.txt`, sends `"1"` and `"[END]"` immediately without calling the LLM.
      - Any other command (intended: `GET_LEVEL`, `LEVEL_UP`): Streams `client.add_message(..., llm_provider="openai", model_name="gpt-4o", stream=True)` chunks to `websocket`, then sends `"[END]"`.
  - `async main()`: Awaits `setup_level_assistant()`, starts `websockets.serve(handler, "0.0.0.0", 2027)`, and awaits `asyncio.Future()`.

### 4.3 `ai_server.py` — Minimal Flask `/chat` Prototype

- **Transport:** Flask HTTP on `127.0.0.1:5000` (`app.run(port=5000)`)
- **Configuration:** Contains literal placeholder `API_KEY = <key>` on line 9 (must be replaced with a valid string or `os.getenv(...)` before running).
- **Functions & Routes:**
  - `async ask_ai(message)`: Creates a new `BackboardClient`, a new `"Unity NPC"` assistant (`"You are an NPC inside a video game. Reply briefly."`), and a new thread; streams `gpt-4o` chunks until `chunk["type"] == "message_complete"` and returns `final_text`.
  - `POST /chat` (`chat()`): Reads `request.json["message"]`, runs `asyncio.run(ask_ai(player_msg))`, returns JSON `{"reply": response}`.

### 4.4 `npc_server.py` — Persistent-Thread Flask `/talk` Prototype

- **Transport:** Flask HTTP on `127.0.0.1:5000` (`app.run(port=5000)`)
- **Configuration:** Contains literal placeholder `client = BackboardClient(api_key=<key>)` on line 7 (must be replaced before running).
- **Functions & Routes:**
  - `async setup()`: Executed once at import time via `asyncio.run(setup())`. Creates `"NPC"` assistant (`"You are a character inside a sci-fi FPS game. You remember the player across sessions."`) and one shared `thread_id`.
  - `POST /talk` (`talk()`): Reads `request.json["message"]`, runs `client.create_message(thread_id=thread_id, role="user", content=player_msg)`, `client.run_thread(thread_id=thread_id)`, `msgs = await client.list_messages(thread_id=thread_id)`, and returns JSON `{"reply": msgs[-1].content}`.

### 4.5 `story_server.py` — Minimal Flask `/story` Prototype

- **Transport:** Flask HTTP on `127.0.0.1:5000` (`app.run(port=5000)`)
- **Configuration:** Contains literal placeholder `API_KEY = <key>` on line 9 (must be replaced before running).
- **Functions & Routes:**
  - `async generate_story()`: Creates a new `"Unity Assistant"` (`"A helpful assistant"`) and thread, prompts `"Tell me a short story about a robot learning to paint."` with `gpt-4o` streaming, returns `final_text`.
  - `GET /story` (`get_story()`): Runs `asyncio.run(generate_story())`, returns JSON `{"text": text}`.

---

## 5. Getting Started

### Prerequisites

- **Python 3.x**
- A **Backboard.io API key** (with OpenAI `gpt-4o` access enabled)

### Installation

Because the repository has no `requirements.txt`, install all required packages directly:

```bash
pip install backboard-sdk websockets flask python-dotenv
```

### Environment Variables

Create a `.env` file in the repository root (`GrudgeArtOnline/.env`) for `ai_chat.py` and `level_manager.py`:

```env
BACKBOARD_API_KEY=your_backboard_api_key_here
```

> **Important:** `ai_server.py`, `npc_server.py`, and `story_server.py` do **not** use `python-dotenv`—they currently contain `<key>` syntax placeholders. Replace `<key>` with your API key string (or switch them to `os.getenv("BACKBOARD_API_KEY")` with `load_dotenv()`) before running those three scripts.

### Running the Servers

Run the two Unity WebSocket servers in separate terminals:

```bash
# Terminal 1: Boss / Enemy streaming dialogue on ws://0.0.0.0:8765
python ai_chat.py

# Terminal 2: Persistent Level Manager on ws://0.0.0.0:2027
python level_manager.py
```

Or run one of the Flask prototypes (only one at a time, as all three bind port `5000`):

```bash
python ai_server.py     # POST http://127.0.0.1:5000/chat
python npc_server.py    # POST http://127.0.0.1:5000/talk
python story_server.py  # GET  http://127.0.0.1:5000/story
```

---

## 6. Testing & Verification

There are **no automated tests** in this repository. Use the manual verification steps below after starting the relevant server:

### Verify `level_manager.py` (Port `2027`)

Using Python's `websockets` package (or any WebSocket client like `websocat`):

```python
import asyncio
import websockets

async def test_level_manager():
    async with websockets.connect("ws://localhost:2027") as ws:
        for cmd in ["GET_LEVEL", "LEVEL_UP", "GET_LEVEL", "RESET_LEVEL"]:
            await ws.send(cmd)
            chunks = []
            while True:
                msg = await ws.recv()
                if msg == "[END]":
                    break
                chunks.append(msg)
            print(cmd, "->", "".join(chunks))

asyncio.run(test_level_manager())
```

Expected behavior:
- `GET_LEVEL` returns `"1"` on a fresh run and creates `save_game.txt` containing a thread UUID.
- `LEVEL_UP` returns `"2"`.
- Restarting `level_manager.py` and sending `GET_LEVEL` again should still return `"2"`.
- `RESET_LEVEL` overwrites `save_game.txt` with a new thread UUID and returns `"1"`.

### Verify `ai_chat.py` (Port `8765`)

Connect to `ws://localhost:8765`, send a string such as `"I challenge you!"`, and read frames until `"[END]"`.

### Verify Flask Prototypes (Port `5000`)

After replacing `<key>` in the target file:

```bash
# ai_server.py
curl -X POST http://127.0.0.1:5000/chat -H "Content-Type: application/json" -d "{\"message\": \"Hello merchant!\"}"

# npc_server.py
curl -X POST http://127.0.0.1:5000/talk -H "Content-Type: application/json" -d "{\"message\": \"Remember me?\"}"

# story_server.py
curl http://127.0.0.1:5000/story
```

---

## 7. Developer Editing Guide

### Recipe 1: Change the Boss / NPC Personality or Model
- **Where:** `ai_chat.py` (`setup_global_assistant` and `handler`)
- **How:**
  - Edit `name` and `system_prompt` in `client.create_assistant(...)` inside `setup_global_assistant()`.
  - To switch models, change `llm_provider="openai"` and `model_name="gpt-4o"` in `client.add_message(...)` inside `handler()`.

### Recipe 2: Persist Boss Memory Across Reconnects (Like `level_manager.py`)
- **Where:** `ai_chat.py` (`handler`)
- **How:** Currently `handler()` calls `await client.create_thread(assistant_id)` on every new WebSocket connection. To persist memory across sessions, either:
  1. Reuse a thread ID saved to disk (copying the `load_saved_thread()` / `save_thread()` pattern from `level_manager.py`), or
  2. Have the Unity client send a `player_id` on connect and map `player_id -> thread_id` in a JSON file.

### Recipe 3: Add New Commands to the Level Manager
- **Where:** `level_manager.py` (`setup_level_assistant` and `handler`)
- **How:**
  1. Document the new command (e.g., `SET_LEVEL 5` or `ADD_XP 50`) in the `system_prompt` inside `setup_level_assistant()`.
  2. If the command needs deterministic server-side handling (like `RESET_LEVEL`), add an `if message == "...":` branch inside `handler()` before `client.add_message(...)`, and make sure to send `await websocket.send("[END]")` before `continue`.

### Recipe 4: Standardize API Key Loading in the Flask Prototypes
- **Where:** `ai_server.py` (line 9), `npc_server.py` (line 7), `story_server.py` (line 9)
- **How:** Replace `API_KEY = <key>` with the `.env` pattern used in `ai_chat.py`:
  ```python
  import os
  from dotenv import load_dotenv

  load_dotenv()
  API_KEY = os.getenv("BACKBOARD_API_KEY")
  if not API_KEY:
      raise Exception("BACKBOARD_API_KEY not found in .env")
  ```

### Gotchas & Pitfalls

1. **Port `5000` Collision:** `ai_server.py`, `npc_server.py`, and `story_server.py` all call `app.run(port=5000)`. You cannot run more than one of them simultaneously without changing `port=...`.
2. **Literal `<key>` Placeholders:** Running `ai_server.py`, `npc_server.py`, or `story_server.py` unmodified will immediately fail with a Python `SyntaxError` at `<key>`.
3. **Single Global Save in `level_manager.py`:** `save_game.txt` stores one bare `thread_id` string—not a per-player dictionary. All connections share the same level state.
4. **Assistant Creation on Every Startup:** `ai_chat.py` and `level_manager.py` call `client.create_assistant(...)` every time the script starts instead of reusing an existing `assistant_id`. Over many restarts, this creates duplicate Assistants in your Backboard.io account.
5. **No `asyncio.run` Nesting:** The Flask scripts use synchronous Flask + `asyncio.run(...)` per request (`ai_server.py`, `story_server.py`, `npc_server.py`). Do not enable async Flask plugins or run them under an existing event loop without switching to `async def` routes (e.g., `flask[async]` or Quart/FastAPI).
