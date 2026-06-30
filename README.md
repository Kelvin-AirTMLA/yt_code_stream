# Code Without AI — Live on YouTube

This repository documents projects built **live on YouTube** with **no AI agents, no AI-generated code, and no AI-assisted autocomplete**. Every line is written by hand, in real time, with the stream as the record.

---

## What This Is

A public log of live coding sessions where the goal is honest, human-first software development. Viewers watch the full process: thinking out loud, reading docs, debugging, refactoring, and shipping — without outsourcing any of it to an AI.

If you are looking for polished tutorial scripts or copy-paste solutions, this is not that. If you want to see how someone actually works through a problem under pressure, you are in the right place.

---

## The Rules

These are non-negotiable for every stream and every commit in this repo:


| Rule                              | What it means                                                                            |
| --------------------------------- | ---------------------------------------------------------------------------------------- |
| **No AI agents**                  | No Cursor agents, Copilot Chat, ChatGPT, Claude, or similar tools driving the keyboard   |
| **No AI-generated code**          | No pasting blocks produced by an LLM; no "write me a function" workflows                 |
| **No AI autocomplete**            | Tab-completion from models (e.g. Copilot inline, Cursor Tab) is off for the session      |
| **Human authorship only**         | Stack Overflow, official docs, and prior knowledge are fair game — generated text is not |
| **Stream is the source of truth** | What you see on the VOD is what went into the repo                                       |


When in doubt: if a machine wrote it, it does not belong here.

---

## Why Stream Without AI?

- **Transparency** — There is no hidden layer between the problem and the solution.
- **Skill building** — Reading docs, holding context, and debugging are muscles that atrophy when outsourced.
- **Trust** — Viewers and future collaborators know exactly how the code was produced.
- **Honest pacing** — Mistakes, dead ends, and slow searches are part of real engineering, not edited out.

This is not an anti-AI manifesto. AI is a tool many people use productively. This project is simply a deliberate space where it is **not** used, so the work stands on its own.

---

## Livestream


|              |                                    |
| ------------ | ---------------------------------- |
| **Platform** | [YouTube](https://youtube.com)     |
| **Format**   | Live coding + Q&A                  |
| **Schedule** | *Add your recurring day/time here* |
| **Archive**  | *Link to your playlist or channel* |


Subscribe and turn on notifications if you want to catch sessions live. VODs remain available after each stream.

---

## Repository Structure

```
.
├── README.md          # You are here
├── src/               # Application / experiment code (built on stream)
├── notebooks/         # Jupyter notebooks (if applicable)
├── data/              # Datasets (or links — avoid committing large binaries)
└── notes/             # Stream notes, decisions, and open questions
```

Adjust folders as the project grows. Commits during or immediately after a stream should map cleanly to what was shown on screen.

---

## How to Follow Along

1. **Watch live** — Ask questions in chat; answers are part of the process.
2. **Clone the repo** — `git clone <repo-url>` and check out the branch or tag for that episode.
3. **Reproduce locally** — Each stream should end with (or link to) enough setup steps to run the code yourself.
4. **Compare your approach** — Try solving the same problem without AI and see where your path diverges.

---

## Setup

Requirements will vary by project. A typical starting point:

```bash
git clone https://github.com/<your-username>/<this-repo>.git
cd <this-repo>
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Replace with your stack (Node, Rust, etc.) as needed. Document environment details in stream notes or a dedicated `SETUP.md` when things get non-trivial.

---

## Episodes


| #   | Date  | Topic                            | VOD    | Branch / Tag |
| --- | ----- | -------------------------------- | ------ | ------------ |
| 1   | *TBD* | *First stream — project kickoff* | *link* | `ep01`       |


Add a row after each session. Tags or branches per episode make it easy to rewind the codebase to a specific moment in the VOD.

---

## Contributing

This repo is primarily a **broadcast artifact**, not an open-contribution library. If you spot a bug:

- Open an issue with a clear description and, if possible, a timestamp in the VOD.
- Pull requests are welcome for typos, broken links, or setup fixes — not for feature work that was not discussed on stream.

For feature ideas, bring them to the **live chat** so the decision happens in public.

---

## License

*Specify your license (e.g. MIT) or note "All rights reserved" if you prefer.*

---

*Built by hand. Streamed live. No AI in the loop.*