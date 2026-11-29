# baresipy documentation

baresipy is a Python wrapper around [baresip](https://github.com/baresip/baresip), the portable SIP user-agent.

| Page | Contents |
| :--- | :--- |
| [Setup](setup.md) | Install the system and Python dependencies, get SIP credentials, and make a first call. |
| [Configuration](configuration.md) | How baresipy manages its baresip config file, and the full `BareSIP` constructor reference. |
| [Call control](call-control.md) | Transfer, DTMF, barge-in, call metadata and login retries. |
| [Direct calls](direct-calls.md) | SIP calls between two baresipy instances without a registrar, proxy or account credentials. |
| [IVR menus](ivr.md) | Declarative phone-tree menus on top of `BareSIP`. |
| [HTTP/WebSocket gateway](http-gateway.md) | `baresipy.server` exposes a `BareSIP` phone over a FastAPI HTTP and WebSocket API. |
| [OVOS integration](ovos-integration.md) | A voice bot that transcribes the caller with an OVOS STT/VAD pipeline and replies with TTS. |
| [Docker](docker.md) | Run baresipy in a container, and the two-container end-to-end call rig. |
| [Testing](testing.md) | Run the unit suite and the docker e2e rig, and add tests. |
