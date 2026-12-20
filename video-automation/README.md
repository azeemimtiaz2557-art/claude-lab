# CreatorFlow — Video Automation

A mobile-first starting point for a user-controlled video production workflow.

## Current status

This is **Phase 1: dashboard and local project briefs**. It is not yet an AI video generator and does not upload content. The interface deliberately labels integrations as disconnected rather than pretending they work.

## Run locally

Open `index.html` in a modern browser. Project briefs are saved in that browser's local storage.

## Planned integration order

1. Backend job API and persistent job state.
2. Orchestrator for parallel research, scripting, and review tasks.
3. Inspect and adapt the user's existing Python video-generation Skill from Gemini; do not substitute Veo.
4. Voice, thumbnail, captions, and FFmpeg render worker.
5. User approval gate.
6. YouTube OAuth upload; investigate an authorized Rumble publishing route and use a manual handoff if no supported API is available.

## Security

- Never put provider API keys in browser JavaScript or commit them to Git.
- Store secrets only in server-side environment variables.
- Publishing must remain disabled until OAuth, permissions, and the explicit approval gate are implemented.
- A Gemini app conversation is not automatically accessible through the Gemini API. The Skill source/files must be supplied or exported for inspection and integration.

## Cost constraint

Target a zero-cost development path first and do not exceed PKR 500 in paid services without the owner's explicit approval. Free tiers have usage limits and may not support long-running video rendering.
