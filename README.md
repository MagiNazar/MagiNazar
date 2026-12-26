# Hi, I’m Nazar

I’m studying machine learning engineering by building tools and running experiments on my Windows PC. I’m especially interested in what local language models can do with 12 GB of GPU memory.

## [Local AI Lab](https://github.com/MagiNazar/local-ai-lab)

How much slower does a model get when you give it four times as much text? Can it still find one detail buried in the middle?

I’m using a Python benchmark to test that on an RTX 4070. In the [first Hermes 3 pilot](https://github.com/MagiNazar/local-ai-lab/blob/main/results/hermes-pilot.md), the model found **29 of 30** crate labels and correctly reported all **10 missing records**. When the input grew from about 1,000 to 4,000 tokens, the median wait for the first visible text rose from **0.25 to 0.96 seconds**.

The one miss was in the middle of a longer prompt. I’d like to repeat the experiment with different labels to see whether that pattern holds.

## [Ephemera](https://github.com/MagiNazar/ephemera)

I wanted to ask Codex follow-up questions without adding another conversation to my saved threads. Ephemera is an independent Windows client that does just that. It starts in read-only mode and lets you stream replies, switch models and start a fresh session.

[Get Ephemera v0.2.0 for Windows](https://github.com/MagiNazar/ephemera/releases/tag/v0.2.0) · [How sessions and permissions work](https://github.com/MagiNazar/ephemera#privacy-and-permissions)

## How I work

I use Python, Git, Ollama, Open WebUI and Docker. I work with AI assistants on code, debugging and documentation, then test the results on my own machine. Each project documents how I used those tools.
