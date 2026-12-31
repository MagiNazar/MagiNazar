# Hi, I’m Nazar

I’m studying machine learning engineering and building my skills in software development and data analytics through hands-on projects on my Windows PC. I’m especially interested in what local language models can do with 12 GB of GPU memory.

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

How much slower does a model get when you give it four times as much text? Can it still find one detail buried in the middle?

I’m using a Python benchmark to test that on an RTX 4070. In the first Hermes 3 pilot, the model found **29 of 30** crate labels and correctly reported all **10 missing records**. When the input grew from about 1,000 to 4,000 tokens, the median wait for the first visible text rose from **0.25 to 0.96 seconds**.

The one miss was in the middle of a longer prompt. I’d like to repeat the experiment with different labels to see whether that pattern holds.

## Tactical RPG · In Design

I’m designing an original turn-based tactical RPG set in a fantasy world where fallen civilizations left behind strange, still-working machines. I’m exploring what happens when a campaign spans generations. Who inherits the tools your party uncovers, and how do the friendships and rivalries you build shape the next generation’s choices?

## Technical experience

| Project | Engineering I’ve worked on |
| --- | --- |
| [Ephemera](https://github.com/MagiNazar/ephemera#engineering-highlights) | Coordinating local agents, connecting them to Codex with human review before sharing, and benchmarking code generation and review. |
| [Tishari Launcher](https://github.com/MagiNazar/tishari-launcher#engineering-highlights) | Recognizing touch gestures and testing Android animation behavior with simulated strokes. |
| [Media Organizer](https://github.com/MagiNazar/media-organizer#engineering-highlights) | On-device photo comparison and CI/CD with GitHub Actions, from emulator tests to Android trial releases. |
| [Local AI Lab](#local-ai-lab) | Measuring retrieval accuracy and time to first visible text as prompts grow. |

## How I work

I use Python, Git, Ollama, Open WebUI and Docker. I work with AI assistants on code, debugging and documentation, then test the results on my own machine. Each project documents how I used those tools.
