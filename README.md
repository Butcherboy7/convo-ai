# Convo AI

A voice language tutor you talk to in the browser. It listens, checks your grammar, and answers out loud. You can interrupt it while it speaks.

**Built with** Python, LiveKit Agents, Groq (Whisper and Llama 3.3 70B), Cartesia, FastAPI and React.

## How it works

```mermaid
flowchart LR
    B[Browser<br>React] <-->|audio over WebRTC| L[LiveKit]
    B -->|asks for a token| T[Token server<br>FastAPI]
    L <--> A[Agent]
    subgraph A[Voice agent, Python]
        V[Silero VAD] --> S[Whisper<br>speech to text] --> G[Grammar rules] --> M[Llama 3.3 70B] --> C[Cartesia<br>text to speech]
    end
```

- **Grammar rules run before the language model.** About 50 common mistakes, such as "goed" or "he don't", are caught with plain rules. The model is told the exact mistake, so the correction is specific.
- **All session state lives in the agent.** The browser only shows it. The live transcript travels over LiveKit data messages.
- **Refreshing doesn't start a second tutor.** It used to: two agents would join one room and talk over each other. The browser now keeps the same identity after a refresh.

## Run it locally

You need Python 3.12, Node.js, and API keys for [LiveKit](https://livekit.io), [Groq](https://groq.com) and [Cartesia](https://cartesia.ai).

```bash
git clone https://github.com/Butcherboy7/convo-ai.git
cd convo-ai
pip install -r agent/requirements.txt
npm install --prefix frontend
```

Copy `agent/.env.example` to `agent/.env` and fill in your keys. Then start each part in its own terminal:

| Terminal | Folder | Command |
|---|---|---|
| Token server | `agent` | `python token_server.py` |
| Voice agent | `agent` | `python agent.py dev` |
| Website | `frontend` | `npm run dev` |

Open http://localhost:5173 and start talking.

## Deploying

The `Dockerfile` puts the site, token server and agent in one image. `.github/workflows/deploy.yml` deploys it to an AWS EC2 server on every push to `main`.

## What's missing

There are no automated tests yet, and the grammar rules cover English only.

More technical detail is in [HANDOFF.md](HANDOFF.md).
