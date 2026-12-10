# Moss plugin for LiveKit Agents

LLM support for [Moss Inference](https://docs.moss.dev/docs/inference/overview), an
OpenAI-compatible API for real-time agents, serving the `moss/fastlane-1` model.

## Installation

```bash
pip install livekit-plugins-moss
```

## Pre-requisites

Create a project and a project key in the [Moss portal](https://portal.usemoss.dev). Set
`MOSS_PROJECT_ID` and `MOSS_PROJECT_KEY`, or pass `project_id` and `project_key`.

## Usage

```python
from livekit.agents import AgentSession
from livekit.plugins import moss

session = AgentSession(
    llm=moss.LLM(),  # moss/fastlane-1
    # stt, tts, vad, ...
)
```

The default model is `moss/fastlane-1`, the Moss model for voice agents. See
[Models](https://docs.moss.dev/docs/inference/models).
