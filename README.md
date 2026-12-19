# Real-Time Agentic Voice Assistant

[![CI](https://github.com/AbuBakerAttique/real-time-agentic-voice-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/AbuBakerAttique/real-time-agentic-voice-assistant/actions/workflows/ci.yml)

**Talk to your Mac and it answers, uses tools and remembers. Everything runs on the laptop: no cloud, no paid APIs, no data leaves the machine.**

I fine-tuned a 4-billion-parameter language model for it with QLoRA on the same laptop. Correct tool use rose from **80.6% to 89.4%** on 160 new questions, and the assistant usually starts to answer about **1.5 seconds** after you stop speaking.

![A recorded conversation: it calculates, answers from a document, asks before it saves a note, and stops when it is interrupted.](docs/images/demo.gif)

*Real models at real speed, without sound. The questions were spoken by a computer voice.*

<details>
<summary><b>▶️ Show demo video (with sound)</b></summary>

https://github.com/user-attachments/assets/1a1266de-6107-496b-b101-d05c58c7c0ca

</details>

[What it does](#what-it-does) · [Did fine-tuning help?](#did-fine-tuning-help) · [How it works](#how-it-works) · [Measurements](#measurements) · [Try it](#try-it) · [Limitations](#limitations)

## What it does

| You say | It does |
|---|---|
| "What is 18 percent of 240?" | Calls the calculator instead of guessing |
| "Which speech recognition model does this project use?" | Searches your project documents and answers from them |
| "Save a note to call Sam on Monday." | Reads the note back and saves it only after your **yes**, by voice or button |
| "Remember that I prefer tea." | Asks first, then still knows it after a restart. You can see and delete everything |
| "Tell me a long story…" "Stop. What is 12 times 14?" | Stops within about 0.2 seconds and answers the new question |

It can also read and edit project files, show git changes, run tests in a locked Docker box, and use tools of other programs through MCP. Every action that changes something needs your approval.

| It asks before it saves anything | You can interrupt it |
|---|---|
| ![The assistant asks for permission to save a note, with Yes and No buttons.](docs/images/question.png) | ![A story is interrupted and the new question is answered.](docs/images/interrupted.png) |
| **You see and delete what it remembers** | **Results come straight from the test files** |
| ![Saved facts and conversations, each with a Delete button.](docs/images/memory.png) | ![Charts that compare the original model with two fine-tuned versions.](docs/images/results.png) |

<details>
<summary>The setup page: which models run and which tools ask first</summary>

![A list of the models in use and of all tools with their permissions.](docs/images/setup.png)

</details>

## Did fine-tuning help?

**For using tools, yes. For ordinary conversation, no.**

| | Original Qwen3-4B | Fine-tuned (v2) |
|---|---:|---:|
| **Correct tool use**, 160 new questions | 80.6% | **89.4%** (p = 0.001) |
| **Needless tool calls** in everyday chat | **4 of 64** | 19 of 64 |
| General knowledge (MMLU, 1,140 questions) | **70.0%** | 68.3% |
| Maths word problems (GSM8K, 200 questions) | 88.0% | 90.0% (not proven) |

The fine-tuned model calls the right tool more often and asks back when a detail is missing. But it also searches files when nobody asked, and its explanations are very short. So the original model stays the default. The v2 weights are not published yet.

How the comparison was kept fair:

- **The test came first.** The questions were written and frozen before the training data of that version, and they do not appear in it.
- **Version 1 had a problem, and it is reported.** It invented missing details instead of asking. A second test set was frozen, and then version 2 was trained.
- **Damage was measured too**, not only gains: general knowledge, maths and everyday chat.
- **A limit to know:** the test questions and the training templates were drafted with the same AI coding assistant, so results with real users may be lower.

```mermaid
flowchart LR
  Test[(Frozen test set)]
  Data[(Training data)] --> Train[QLoRA fine-tuning]
  Base[Qwen3-4B] --> Train
  Train --> Tuned[Fine-tuned adapter]
  Base --> Eval[Same evaluation]
  Tuned --> Eval
  Test --> Eval
  Eval --> Result([Comparison of accuracy,<br/>task completion and latency])
```

Full story with all mistakes: [evaluation report](docs/EVALUATION.md), [model card](docs/MODEL_CARD.md), [training data](docs/DATASET.md).

## How it works

```mermaid
flowchart LR
  subgraph Browser["Web interface"]
    Mic([Microphone])
    Spk([Speaker])
  end

  subgraph Mac["Backend: everything runs locally on the Mac"]
    VAD[Silero VAD<br/>is someone speaking?]
    STT[Parakeet<br/>speech to text]
    Agent[Agent<br/>LangGraph]
    LLM[Qwen3-4B<br/>original or fine-tuned]
    TTS[Kokoro<br/>text to speech]
    Tools[Tools<br/>with permissions]
    Memory[(Memory<br/>SQLite + Qdrant)]
  end

  Mic --> VAD --> STT --> Agent
  Agent <--> LLM
  Agent <--> Tools
  Agent <--> Memory
  Agent --> TTS --> Spk
  VAD -. user interrupts .-> TTS
```

- **It speaks while it is still writing.** Each sentence becomes sound as soon as it is finished, so you do not wait for the whole reply. Speech recognition is not streaming: each finished sentence of yours is transcribed at once.
- **You can interrupt it.** The browser removes the assistant's own voice from the microphone, so this works without headphones. The history keeps only what you really heard.
- **It remembers what it has read.** The model's working memory (KV cache) is kept between turns, which cut the time to the first word from 891 to 52 ms.
- **It recovers.** If a part fails, the turn is dropped and the assistant listens again.

### The model proposes, the code decides

A language model can be wrong or be tricked by text in a file. So it can only *ask* for a tool. Normal code checks the request, asks you if it changes something, and limits its time.

```mermaid
flowchart TD
  Say([What you said]) --> Decide{Model decides}
  Decide -->|no tool needed| Reply([Spoken reply])
  Decide -->|unclear| Ask([Asks you to clarify])
  Decide -->|tool call| Valid{Arguments valid?}
  Valid -->|no| Decide
  Valid -->|yes| Risk{Sensitive action?}
  Risk -->|yes| Approve{You approve?}
  Risk -->|no| Run[Run tool with a time limit]
  Approve -->|yes| Run
  Approve -->|no| Decide
  Run -->|result or error| Decide
```

27 planted attacks, with a fake model that obeys all of them, changed nothing without approval. Design and security model: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Measurements

M4 Pro with 24 GB, on mains power, with the original model before fine-tuning:

| | Result | Target |
|---|---|---|
| End of speech to first audio, p50 / p95 | 1.44 s / 2.14 s | p50 under 2.5 s |
| The same when the reply uses a tool | 1.64 s / 3.11 s | not set |
| LLM time to first token, p50 | 52 ms (891 ms before prompt caching) | under 500 ms |
| LLM speed, p50 | 86 tokens/s | at least 25 |
| Peak memory, all models loaded | 9.9 GB | under 16 GB |

| Word error rate (lower is better) | Whisper Small | Parakeet 0.6B v2 |
|---|---|---|
| Clean read speech | 3.5% | 2.0% |
| Cafeteria noise as loud as the speaker | 14.8% | 6.9% |
| Accented conversations | 25.5% | 17.3% |

Parakeet replaced Whisper because of these results. The read speech favours it, because it was trained on other recordings from the same collection.

End-to-end latency comes from 48 questions spoken by a synthetic voice, without microphone and speaker delay. All results, methods, limits and the commands to repeat them are in the **[benchmark report](benchmarks/REPORT.md)**.

## Try it

Requirements: Apple Silicon Mac, [Homebrew](https://brew.sh), Chrome, and about 8 GB of free disk besides the Python environment. Developed on a MacBook Pro M4 Pro with 24 GB. Docker is needed only for the tool that runs tests.

```bash
git clone https://github.com/AbuBakerAttique/real-time-agentic-voice-assistant.git
cd real-time-agentic-voice-assistant
./scripts/setup_macos.sh                            # installs, downloads about 6 GB of models once, runs the tests
VOICEAGENT_ALL_TOOLS=true uv run voiceagent --web   # then open http://127.0.0.1:8765 in Chrome
```

Click the circle, allow the microphone and talk.

<details>
<summary>More ways to run it</summary>

```bash
uv run voiceagent                             # in the terminal; use headphones; Ctrl+C to stop
VOICEAGENT_BARGE_IN=true uv run voiceagent    # the same, and you can interrupt it
uv run voiceagent --fail-once llm             # make a part fail, to see it recover
uv run python scripts/chat.py                 # type instead of speaking
uv run python scripts/memory.py               # list or delete what it remembers
uv run python scripts/listen.py               # see what the voice activity detector hears
uv run python scripts/try_model.py tts "Hello there"   # try one model alone
uv run pytest                                 # all tests
```

Without `VOICEAGENT_ALL_TOOLS=true` it has only the five tools of the published tests (time, calculator, file search, git status, notes) and keeps no long-term memory.

</details>

## Limitations

- Answers from documents take longer: about 4 seconds in the recording above, because the model has to read the passages first.
- In a busy place, voices nearby that are almost as loud as the user can still trigger a reply.
- In the terminal you can interrupt it only with headphones, and only with `VOICEAGENT_BARGE_IN=true`. The browser version (`voiceagent --web`) removes the assistant's own voice from the microphone. In one test of about 5 minutes through the MacBook speakers it never interrupted itself; other speakers and rooms were not tested.
- Occasional slow turn, only without `VOICEAGENT_ALL_TOOLS=true`: after 12 remembered exchanges the oldest four are dropped, and the LLM must read the shortened history again (about 840 ms to the first token in the benchmark, and up to 2.4 s with tool results in the history).
- The base model is weak at indirect references to earlier turns: after "What is the capital of Australia?", it could not answer "What city did I ask about?".
- The base model sometimes answers without calling a tool it needs, for example giving the time from an earlier result.
- The fine-tuned model uses tools more reliably, but in ordinary conversation it answers very briefly and sometimes searches files for no reason. The original model is therefore the default ([model card](docs/MODEL_CARD.md)).
- English only. Long-term memory is off by default. Summaries of long conversations can lose details.

## Built with

Python 3.12, asyncio, MLX, LangGraph, MCP, Starlette and WebSockets, Qdrant, SQLite, Docker, pytest, GitHub Actions. The QLoRA training loop and the voice pipeline were written for this project. The web page is plain JavaScript without a framework.

<a id="models"></a>

| Role | Model | Licence |
|---|---|---|
| Language model (fine-tuned with QLoRA) | Qwen3-4B-Instruct-2507, 4-bit | Apache-2.0 |
| Speech-to-text | Parakeet TDT 0.6B v2 (NVIDIA, MLX) | CC BY 4.0 |
| Speech-to-text, alternative | Whisper Small (MLX) | Apache-2.0 (upstream) |
| Text-to-speech | Kokoro 82M | Apache-2.0 |
| Voice activity detection | Silero VAD | MIT |
| Embeddings | BGE-small-en-v1.5 | MIT |

Why these were chosen, with memory estimates and risks: [docs/FEASIBILITY.md](docs/FEASIBILITY.md).

## Documents

| | |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Design, security model and the reasons for each choice |
| [Evaluation report](docs/EVALUATION.md) | Original model, v1 and v2, with intervals and mistakes |
| [Benchmark report](benchmarks/REPORT.md) | Speed, speech recognition, interruption |
| [Model card](docs/MODEL_CARD.md), [dataset card](docs/DATASET.md) | The fine-tuned adapter and its training data |
| [Feasibility study](docs/FEASIBILITY.md) | Models and licences that were considered |
| [Project plan](PROJECT_PLAN.md) | The 15 phases and their acceptance criteria |

## Privacy

All speech processing and inference run on your Mac. The network is needed only to install dependencies and download models. The assistant does not save audio. Notes, and with `VOICEAGENT_ALL_TOOLS=true` also facts and conversations, are stored in `storage/` on your Mac.

## Licence

The code is under the [Apache License 2.0](LICENSE). The models and public datasets are not part of it and keep their own licences, listed [above](#models) and in the [dataset card](docs/DATASET.md).
