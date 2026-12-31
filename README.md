# Hi, I’m Nazar

I’m studying machine learning engineering and building my skills in software development and data analytics through hands-on projects on my Windows PC. I’m especially interested in how to tell when a local AI system is fast enough, accurate enough and worth trusting for a particular task.

## [Ephemera](https://github.com/MagiNazar/ephemera)

<a href="https://github.com/MagiNazar/ephemera"><img align="right" src="https://maginazar.github.io/MagiNazar/ephemera/quill.svg" width="120" alt="Silver quill with flickering blue flames"></a>

I built Ephemera because I wanted to explore an idea with Codex without keeping a saved conversation. It’s grown into a local-first Windows workspace where I can assign different models to analyze a project, draft code and review it.

The preview also lets Codex coordinate local specialists. I write a separate online brief, then edit or withhold each local report before it goes back to Codex.

[Stable Windows release · v0.2.0](https://github.com/MagiNazar/ephemera/releases/tag/v0.2.0) · [Try the v0.5.0 preview](https://github.com/MagiNazar/ephemera#run-on-windows) · [What six configurations missed](https://github.com/MagiNazar/ephemera#engineering-findings)

<br clear="right">

## [Tishari Launcher](https://github.com/MagiNazar/tishari-launcher)

<a href="https://github.com/MagiNazar/tishari-launcher"><img align="right" src="https://raw.githubusercontent.com/MagiNazar/tishari-launcher/main/docs/howl.png" width="120" alt="Tisha the silver wolf pup howling"></a>

I wanted a little more personality in the way I interact with ChatGPT on my phone. Enter Tisha, a silver wolf pup who lives on your screen and opens ChatGPT with a double tap.

Tishari Launcher is a lightweight Android companion that floats above other apps, complete with her own animations and expressions. The current release candidate (still labeled Lumi Launcher) requires no internet access, collects no personal data, and can't read your conversations.

<br clear="right">

## [Media Organizer](https://github.com/MagiNazar/media-organizer) · Android alpha

What if you could turn a few spare minutes into a game of rediscovering your camera roll? I’m building an offline Android app with short swipe challenges and side-by-side comparisons of similar photos. Keeping a favorite counts just as much as clearing out a duplicate. The app does its comparisons on your phone and saves no review history.

## Nazar Analytics · In Planning

I’m designing a free, privacy-focused portfolio analytics app to answer a question I’ve had as an investor. How could I use my next contribution to bring my portfolio closer to my target allocations?

I plan to make the app work offline without a brokerage login, keep balances on your device and show the math behind each estimate.

## Local AI Lab

I’m using my own PC as a machine learning engineering lab. My goal is to follow a request from the Python code that sends it to the model running on my GPU, explain where the time and memory go, and design a test that tells me whether a change actually helped.

**What I’ve built.** I set up local inference with Ollama and Open WebUI. With AI assistance, I built a Python benchmark that hides a fact at different positions in a document or leaves it out entirely. I can replay a run and check the scoring against the answer key without running the model again.

**What I’ve learned.** In a 40-question pilot, the model found **29 of 30** labels and correctly reported **all 10** missing records. Quadrupling the input from roughly 1,000 to 4,000 tokens nearly quadrupled the median wait for the first visible text, from **0.25 to 0.96 seconds**. The only miss was in the middle of a longer prompt. I want to repeat the test with new labels and compare models on identical inputs before drawing conclusions about position.

**What I’m learning next.** I want to build a document Q&A system and find out where it fails. Does keyword search or embedding search put the right passage in the top three results? Once the model has that passage, can it cite the evidence accurately? When the evidence is missing, will it say so?

## Tactical RPG · In Design

I’m designing an original turn-based tactical RPG set in a fantasy world where fallen civilizations left behind strange, still-working machines. I’m exploring what happens when a campaign spans generations. Who inherits the tools your party uncovers, and how do the friendships and rivalries you build shape the next generation’s choices?

## Technical experience

| Project | Engineering I’ve worked on |
| --- | --- |
| [Ephemera](https://github.com/MagiNazar/ephemera#engineering-highlights) | Coordinating local agents, connecting them to Codex with human review before sharing, and benchmarking code generation and review. |
| [Tishari Launcher](https://github.com/MagiNazar/tishari-launcher#engineering-highlights) | Recognizing touch gestures and testing Android animation behavior with simulated strokes. |
| [Media Organizer](https://github.com/MagiNazar/media-organizer#engineering-highlights) | On-device photo comparison and CI/CD with GitHub Actions, from emulator tests to Android trial releases. |
| [Local AI Lab](#local-ai-lab) | Running local inference with Ollama, designing controlled Python experiments, measuring response latency and replaying saved trials to verify scores. |

## How I work

I use Python, Git, Ollama, Open WebUI and Docker. I work with AI assistants on code, debugging and documentation, then test the results on my own machine. Each project documents how I used those tools.
