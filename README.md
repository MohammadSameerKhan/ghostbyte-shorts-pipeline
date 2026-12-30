# GhostByte

GhostByte makes and uploads YouTube Shorts by itself. Every 3 hours it picks a topic, writes a script, renders the video and posts it.

It isn't running at the moment. The Shorts it posted are [on the channel](https://www.youtube.com/@GhostByte-c5q/shorts).

![GhostByte workflow](workflow.png)

## How it works

1. An n8n schedule trigger starts the run.
2. Gemini writes a title, a script under 60 seconds and search keywords. The topic rotates between subjects such as space, psychology, history and money.
3. A render service on my network adds a voiceover and stock footage and builds the video.
4. n8n reads the finished file and uploads it through the YouTube Data API.

## Running it

Import `workflows/GhostByte Auto Upload.json` into n8n. You'll need:

- a Google Gemini API key
- a render service that n8n can reach (change the local address in the workflow to yours)
- YouTube Data API OAuth credentials

## Setup notes

- Start Docker with `-v /tmp:/data` so the nodes can share files.
- Gemini sometimes wraps its JSON in code fences. The workflow strips them before reading it.
