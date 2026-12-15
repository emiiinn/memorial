# Memorial RAG + SQL: a fully local hospital chatbot

A Turkish-language chatbot that answers questions about hospital data **without sending a single byte to an online LLM**. Documents are searched with RAG, aggregate questions are answered by a text-to-SQL agent, and a small router decides which one should handle each question. Everything (models, embeddings, vector store, database, API, UI) runs on one local machine.

> **Note:** This is an internship project and is not an official product of any company. The data in this repository is **synthetic sample data**. No real patient, doctor or financial records are included.

---

## The story

I built this during my internship in the Data Management & Business Intelligence department at Memorial Sağlık Yatırımları. The goal sounded simple: *a chatbot that can answer questions about the hospital's data*, for example "what is the hospital's monthly revenue?"

**1. The privacy problem.** Hospital data cannot be handed to an online LLM. Patient and financial records must not leave the hospital, so cloud APIs were out. The whole system had to run **locally**, on the hospital's own machine, with open models served by [Ollama](https://ollama.com).

**2. First attempt: RAG.** I turned the hospital's documents (doctor, patient and branch records) into chunks, embedded them and stored them in a local vector database. This works well for questions about a single record, like *"Tell me about Dr. X"*.

**3. Where RAG breaks.** RAG only sees the few chunks it retrieves (top 5 here), never the whole dataset. Questions like *"What is the average length of stay?"* or *"Which doctors have the most leave?"* need every record to be scanned, and RAG cannot answer them reliably.

**4. Second attempt: text-to-SQL.** I loaded the same data into a SQLite database and added an agent that reads the schema, writes SQL, runs it on a read-only connection and corrects itself when something looks wrong. Counting, averaging, ranking and filtering are now exact.

**5. The decision layer.** Now there were two systems and no one to choose between them. I put a **router** in front. For each incoming question it decides whether it is a *"look at one record"* question (RAG) or a *"scan many records"* question (SQL), and sends it to the right branch. Cheap, deterministic rules run first; a small LLM only handles the cases the rules cannot decide.

The rest of this README describes how it works and how to run it.

---

## Architecture

```mermaid
flowchart TD
    UI["Flutter web chat UI"] -->|"POST /sor"| API["FastAPI backend"]
    API --> R{"Router<br/>cache → rules → LLM"}
    R -->|SQL| SQL["Text-to-SQL agent<br/>(smolagents CodeAgent)"]
    R -->|RAG| RAG["RAG pipeline<br/>(bge-m3 + Chroma + LLM)"]
    R -->|DIGER| OTH["Small talk / unsupported"]
    SQL --> DB[("hastane_v2.db<br/>SQLite, read-only")]
    RAG --> VDB[("vector_db/<br/>Chroma")]
    SQL --> F["Answer formatter"]
    RAG --> F
    OTH --> F
    F --> LOG["Query logger<br/>(.log + .jsonl)"]
    F --> UI
```

The same source files in `documents/` are prepared **twice, for two different purposes**: once to be *counted* (SQLite) and once to be *read* (vector store).

### The router

| Stage | What it does |
| :--- | :--- |
| 1. Cache | An identical (normalized) question is answered instantly with its previous label. |
| 2. Rules | Regexes catch the clear cases at zero cost: greetings → `DIGER`, norm/policy wording ("olmalıdır", "prosedür") → `RAG`, aggregation + factual wording ("kaç … var", "toplam … yaptı") → `SQL`. |
| 3. LLM | Anything else goes to a small non-thinking model (`qwen3:4b-instruct`, temperature 0). It can only answer `SQL` or `RAG`. |
| 4. Fallback | If the LLM output is unusable, the router falls back to the rules and then to `RAG`. |

The prompt contains no keyword list, only a decision test: *how many records must be looked at to answer this?* Examples near the boundary teach the model the difference:

| Question | Route | Why |
| :--- | :---: | :--- |
| Dr. Ergene'nin kaç gün izni kaldı? (How many leave days does Dr. Ergene have left?) | RAG | Contains "kaç", but concerns one person |
| Doktorların ortalama kalan izni kaç gün? (Average remaining leave of all doctors?) | SQL | Needs every record |
| Dr. Batur'un memnuniyet puanı kaç? (Dr. Batur's satisfaction score?) | RAG | One record |
| Dr. Batur en yüksek memnuniyete sahip doktor mu? (Is Dr. Batur the most satisfying doctor?) | SQL | One name, but it asks for a comparison |
| Bir hastaya en fazla kaç gün ilaç yazılabilir? (Max days of medication per patient?) | RAG | A rule, answered by a policy text |
| Bu ay kaç hastaya ilaç yazıldı? (How many patients were prescribed this month?) | SQL | A count over records |

### The SQL agent

* A [smolagents](https://github.com/huggingface/smolagents) `CodeAgent` with exactly two tools: `get_db_schema()` and `run_sql_query()`.
* The database connection is opened with `mode=ro`, so writes are refused at the connection level instead of relying on a prompt saying "only SELECT".
* **Column meanings live next to the column** in the schema shown to the model (`gorev_yil -- years in service = EXPERIENCE`, `haftalik_nobet -- weekly NIGHT SHIFTS, NOT leave`). Early on the agent answered "experienced doctors" with the wrong column and "annual leave" with `night_shifts * 52`: valid SQL, silently wrong answers.
* **Real text values are listed in the schema**, so the agent copies `'Üroloji'` instead of guessing `'uroloji'` (SQLite's case-insensitive matching only covers ASCII, so Turkish letters matter).
* **A result checker feeds errors back to the agent.** A query that returns 0 rows because of a misspelled filter, or a `GROUP BY` on a column where every value is unique (e.g. diagnosis), raises a `ValueError` that the agent must handle instead of returning a confident wrong answer.
* Two views (`v_yatis_detay`, `v_doktor_ozet`) pre-join the tables so a small model does not have to guess JOINs.

### The RAG branch

* Parsing and chunking depend on the file type: **one chunk per Excel row**, **one chunk per record block in `.txt`** (split on the `-----` separators), and a 800-character sliding window with 150 overlap for PDFs (not used by this dataset). Sheet and row numbers are kept as metadata, not in the embedded text.
* Embeddings: [`BAAI/bge-m3`](https://huggingface.co/BAAI/bge-m3), stored in [Chroma](https://www.trychroma.com/) with cosine similarity, top 5 chunks per question.
* The answer prompt tells the model to stay inside the retrieved context and to say "Bu bilgi elimdeki belgelerde yok" instead of inventing names, numbers or dates. That sentence is detected and flagged as `BİLGİ_BULUNAMADI`.

### Models

| Task | Model | Notes |
| :--- | :--- | :--- |
| Routing | `qwen3:4b-instruct-2507-q4_K_M` | Small, non-thinking, one-word output |
| SQL agent | `qwen2.5-coder:7b` | `num_ctx=12288` (the prompt is ~4,400 tokens; Ollama's default 4,096 would silently truncate it) |
| RAG answer | `qwen3:8b` | Natural-language answer from retrieved context |
| Embeddings | `BAAI/bge-m3` | Same model for indexing and querying |

---

## Data

Source files in `documents/` hold the same hospital information in two formats (`.txt` records and `.xlsx` tables), which the SQL pipeline merges into one canonical schema.

| Table | Kind | Rows | Notes |
| :--- | :--- | ---: | :--- |
| `subeler` | entity | 10 | Branches (real-scale capacity and revenue figures) |
| `doktorlar` | entity | 40 | Sample of doctors |
| `hastalar` | entity | 40 | Sample of patients |
| `yatislar` | event | 40 | Admissions, unique on (`hasta_tc`, `giris_tarihi`) |
| `doktor_islemleri` | event | 495 | Procedures performed by doctors |
| `hizmetler` | event | 175 | Services given during an admission |

Plus the views `v_yatis_detay` and `v_doktor_ozet`. The loader in `create_sqlDB.ipynb` is configuration-driven: adding a file with the same layout is a single registry line. It normalizes dates, TC numbers and currency, resolves foreign keys, upserts rows in one transaction and runs a set of validation checks before reporting success.

---

## Project structure

```
.
├── create_sqlDB.ipynb        # documents/ → hastane_v2.db (SQLite) with validation
├── create_raq_vectorDB.ipynb # documents/ → chunks.jsonl → vector_db/ (Chroma)
├── query.ipynb               # RAG, SQL agent, router and dispatcher
├── run_backend.py            # Loads query.ipynb and serves the FastAPI app (/sor)
├── query_logger.py           # Writes every query to a .log and a .jsonl file
├── serve_web.py              # Serves the built Flutter web app on port 3000
├── inspect_db.py             # Prints tables/views and their columns
├── chunks.jsonl              # Human-readable view of what was embedded (94 chunks)
├── documents/                # Synthetic source data (.txt / .xlsx)
├── chatbot_web/              # Flutter web chat UI
└── sunum.html                # Detailed architecture presentation (open in a browser)
```

`hastane_v2.db` and `vector_db/` are generated and git-ignored.

---

## Getting started

### Prerequisites

* Python 3.10+
* [Ollama](https://ollama.com) running locally (`http://localhost:11434`)
* [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.12.0`) to build the web UI
* Enough RAM/VRAM for 7–8B models. It was developed on a **4 GB VRAM** GPU, which works but swaps models in and out, see [Performance](#performance).

### 1. Install

```bash
git clone https://github.com/emiiinn/memorial.git
cd memorial

pip install pandas openpyxl pymupdf langchain-text-splitters \
            sentence-transformers chromadb requests \
            smolagents litellm fastapi uvicorn pydantic

ollama pull qwen3:8b
ollama pull qwen2.5-coder:7b
ollama pull qwen3:4b-instruct-2507-q4_K_M
```

The first run downloads `BAAI/bge-m3` (about 2.2 GB).

### 2. Build the databases

`create_raq_vectorDB.ipynb` and `query.ipynb` start with an `os.chdir(...)` cell pointing at the author's machine. **Change that path to this repository's folder** in both. `create_sqlDB.ipynb` works from the folder Jupyter was started in, so launch Jupyter from the repository root. Then run:

1. `create_sqlDB.ipynb`, which creates `hastane_v2.db`
2. `create_raq_vectorDB.ipynb`, which creates `chunks.jsonl` and `vector_db/`

### 3. Start the backend

```bash
python run_backend.py
```

This loads `query.ipynb` (models, database, router) and serves `http://127.0.0.1:8000/sor`.

### 4. Build and open the UI

```bash
cd chatbot_web
flutter pub get
flutter build web
cd ..
python serve_web.py
```

Open <http://127.0.0.1:3000>.

### Calling the API directly

```bash
curl -X POST http://127.0.0.1:8000/sor \
     -H "Content-Type: application/json" \
     -d '{"soru": "Kardiyoloji servisinde kaç hasta yattı?"}'
```

```json
{ "etiket": "SQL", "cevap": "…", "hata": null }
```

`etiket` is the route that was taken (`SQL`, `RAG` or `DIGER`). On failure, `cevap` is `null` and `hata` holds the error message.

---

## Performance

From my own test log of 41 queries (18 RAG, 12 SQL, the rest greetings or failures):

* 34 of 41 completed successfully (about 83%)
* Average response time was about **121 seconds**, longest 639 s

Most of that is not inference. Three models share a 4 GB GPU, so every time a question switches branch Ollama reloads a model from disk. The router's rule layer exists partly to avoid LLM calls, and a GPU with enough memory to keep all three models loaded should make this much faster. This is a small test log, not a benchmark.

---

## Design principle

Instead of asking a model to behave, make misbehaving impossible:

* read-only database connection instead of "only write SELECT" in the prompt
* column meanings placed *inside* the schema instead of repeating rules at the top of the prompt
* a `ValueError` that turns a silent wrong answer into an error the agent has to fix
* a router limited to two outputs, with deterministic rules before the LLM and a safe default after it

---

## Limitations

* The dataset is a small synthetic sample (40 doctors, 40 patients, 40 admissions), so the system has not been evaluated at real hospital scale.
* The `DIGER` branch (greetings, "who are you?") returns a fixed message and does not hold a conversation.
* There is no authentication, and the API allows any origin (CORS `*`). It is meant to run on `localhost` only; do not expose it to a network as is.
* Questions are answered independently; the chatbot has no conversation memory.
* Dependency versions are not pinned and there is no automated test suite yet.

## Logs

Every request is written to `sorgu_loglari.log` and `sorgu_loglari.jsonl` (question, route, answer, duration, error stage). Both are git-ignored. If you run this on real data, treat the logs as sensitive.

## License

No license specified yet.
