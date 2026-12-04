# EyeOfTheTiger Cloud Documentation

Connect your camera to the EyeOfTheTiger platform for remote access from
anywhere. Your agents talk to the platform over HTTPS, so no VPN or
port forwarding is required.

## What's Here

| Guide | Description |
|---|---|
| [Connect to the Portal](connect-to-portal.md) | Link your camera, get an API key, test with curl and MCP |
| [Minimal examples](minimal_examples/) | Smoke-test every endpoint (bash + MCP): snapshot, clip, **audio clip**, **live-stream**, status, library, usage |
| [Marketplace](marketplace.md) | Install apps from the portal's Marketplace, pay with credits, and publish your own app step by step, starting from the [Hello, world template](https://github.com/eyeofthetiger-ai/hello-world-app) |
| [Recordings kept on your EOT-1](recordings-on-request.md) | Keep continuous recording on the EOT-1, fetch whole segments or clips cut on the EOT-1, or have them delivered straight to your own storage |
| [Apps](../local/apps/README.md) | What apps are, and how running on your EOT-1 compares with running in the cloud (`cpu-tiny`, `cpu-small` or `gpu-l4`) |

## Live streaming and audio

- Live streaming for remote viewing is now available. Use
  `POST /api/v1/cameras/:id/live-stream/start` and `stop`, and
  `GET /api/v1/cameras/:id/live-stream` for the playback URL.
- USB microphone support is now available end to end. This includes
  `GET /api/v1/cameras/:id/audio/clip`, `POST /api/v1/cameras/:id/audio/continuous-recording/*`,
  and `?kind=audio_clip|audio_continuous` in the library. Check
  `microphone.connected` from `GET /status` first.

## Network and USB cameras

Run IP cameras and USB webcams alongside the EOT-1's own camera: see
[cameras.md](cameras.md).

## More coming soon

Cloud integration guides for Anthropic, OpenAI, Google, and others are in
progress and will appear here as the platform is built out. Minimal-example
scripts for the new audio and live-stream endpoints follow the same pattern as
`cloud/minimal_examples/api-capture`. See `local/minimal_examples/README.md`
for the local equivalent.
