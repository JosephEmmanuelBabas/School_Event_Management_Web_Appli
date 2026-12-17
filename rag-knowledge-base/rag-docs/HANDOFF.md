# Eventer RAG knowledge base: setup notes for the backend

This is the knowledge base for our Local RAG Agent. It covers Eventer: the code, Activities 2â€“6, the Midterm and the timeline. It is built for the prof's `local-rag-ollama-guide.pdf` setup: `ingest.py`, Chroma, `nomic-embed-text` and `llama3.1:8b`.

**Do not ingest this file or `test-questions.csv`.** Ingest only the `docs/` folder.

## 1. What to copy

Copy everything inside `rag-knowledge-base/rag-docs/docs/` into your RAG project's `docs/` folder, then run `python ingest.py`.

- **Count:** 43 Markdown files, 533 chunks with the guide's settings (1,000 characters each, 150 overlap). Ingestion embeds them in batches of 32, which takes a few minutes.
- **Original PDFs:** don't add them as well. Every PDF is already converted inside `docs/` as cleaned Markdown, and adding the PDFs would index every fact twice. The PDFs also extract badly: table cells get scrambled, while the `.md` versions have real tables.
- **No `.sql` or `.java` files:** the guide's `ingest.py` only reads `.pdf .md .txt .docx` and skips the rest without warning. The code is explained in prose instead, in the `code-*.md` files.

## 2. File naming

The guide uses `path.name`, the filename only, as the chunk ID (`f"{source}:{i}"`). **Two files with the same name would overwrite each other**, even in different subfolders. Every file here has a unique name. Keep them unique if you add files.

| Prefix | Contents |
|---|---|
| `g2-` | Project overview and timeline (start here) |
| `act2-` â€¦ `act6-` | The activity documents, converted from PDF and split by section |
| `midterm-` | The Midterm document, split by section |
| `code-` | How the codebase works, explained in prose |
| `repo-` | The repo's own README and docs |

## 3. Settings to change from the guide

| Setting | Guide default | Use | Why |
|---|---|---|---|
| `CHAT_MODEL` in common.py | `gpt-oss:20b` | `llama3.1:8b` | Required by the prof |
| `EMBED_MODEL` | `nomic-embed-text` | keep | Required by the prof. If you ever change it, delete `chroma_db/` and re-ingest |
| `NUM_CTX` | 8192 | keep 8192 | 6 chunks Ã— 1,000 chars fits comfortably |
| `k` in `retrieve()` / rag.py | 4 | try **6** | Many questions span several groups or activities |
| `temperature` | 0.2 | keep | Fewer invented details |

**llama3.1:8b is weaker at tool calling than gpt-oss:20b** (the guide says so itself). Get the plain `rag.py` working well first. Add the agent version (`agent.py`, section 08) only after that, and expect it to sometimes skip the search tool.

## 4. Recommended small upgrade: label every chunk

The guide's `chunk()` splits text every 850 characters with no context, so a chunk from the middle of a file doesn't know which activity or group it belongs to. We added self-describing headings inside the files, for example `## Activity 6 â€¦ â€“ VII. Recovery Simulation â€“ Group 9 â€¦`, but that doesn't reach every chunk.

A two-line change in `index_chunks()` fixes it by putting the filename in front of each chunk before embedding:

```python
batch = chunks[start : start + BATCH]
labelled = [f"[{source}] {c}" for c in batch]          # add this line
collection.upsert(
    ids=[f"{source}:{start + i}" for i in range(len(batch))],
    documents=labelled,                                 # was: batch
    embeddings=embed(labelled),                         # was: embed(batch)
    metadatas=[{"source": source, "chunk": start + i} for i in range(len(batch))],
)
```

The filenames are descriptive, such as `act6-recovery-simulation.md` and `midterm-flaw-review-and-incident-design-group09.md`, so this alone noticeably improves retrieval.

## 5. Things the bot should know about the content

- **Activities 4, 5 and 6 are mostly about other groups' databases** (Groups 1 and 3â€“11), not about Eventer. Group 2 did cross-group DBA work on them. `g2-project-overview.md` explains which activity covers whose database.
- **The Midterm proposed fixes that are not implemented yet** (case-sensitive login, grade-level list, triggers and others). The files say this explicitly, so the bot can tell "proposed in the Midterm" apart from "in the code".
- **`repo-user-roles-early-plan.md` is an outdated planning document.** Its role names (`app_admin_grp`) were replaced by `event_owner` and `event_app`. The file starts with a note saying so.
- **Screenshots in the PDFs are not included.** Their written interpretations are.
- **No real passwords are included.** The only password-like strings are placeholders or test statements quoted in the activities, such as `CREATE USER test_user WITH PASSWORD '123'` used to prove a role is denied.

## 6. Testing

`test-questions.csv` has 22 questions, each with the file that should be retrieved. This follows the guide's section 09 advice:

1. For each question, run `retrieve(question, k=6)` and check that `expected_source` is among the hits.
2. Count the hits. Re-run after any change (chunk size, k, the labelling upgrade) and compare.
3. Then ask `rag.py` the same questions and read the answers and citations.

## 7. Re-ingesting after edits

If you edit or shorten a file, delete the `chroma_db/` folder before running `python ingest.py` again. Otherwise old high-numbered chunks of that file stay in the index (the guide's "If a file shrinks" note).

