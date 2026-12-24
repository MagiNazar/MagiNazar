# Hi, I’m MagiNazar

I’m learning machine learning engineering by building a local AI lab on a Windows PC with 12 GB of GPU memory.

## How much context can I actually use?

I’ve configured four models in Ollama with context windows ranging from 8K to 64K tokens. The setting is easy to change. The interesting question is how much text each model can handle before responses slow down or it starts missing details.

My next project is a Python benchmark. I’ll put a known fact at different positions in a long document, ask the same question, and record whether the model finds it, how long it takes to answer, and how much GPU memory it uses.

## What I’ve built so far

- Connected local language models to Open WebUI for everyday chat.
- Added text-to-speech with Kokoro running in Docker.
- Set up a separate image generation workflow with reForge and NoobAI-XL.

I’m using this project to practice Python, Git, and experimental design. I’ll share results here once I can reproduce them.
