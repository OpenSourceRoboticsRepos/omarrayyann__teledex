# CLAUDE.md

## What this is

TeleDex (IROS 2026, "TeleDex: Accessible Dexterous Teleoperation") is a small Python package
(`teledex`, PyPI) that turns a phone into a 6-DoF teleoperation device. The TeleDex iOS app
(App Store, closed source; ARKit) or an Android phone (WebXR page, `teledex/web.py`) streams
its pose, a Button, a Toggle and optional hand landmarks to a `teledex.Session` on the
computer; the session maps them onto MuJoCo frames or robot targets. An optional 3D-printed
holder (`printables/`) tracks finger motion. Robot experiments in the paper used real arms
and hands; the repo contains the library, MuJoCo demos and the rendezvous server only.

## Build

```bash
pip install .                 # numpy, scipy, websockets, qrcode
pip install ".[web]"          # + aiortc for Android phones
pip install mujoco>=4.2       # for the MuJoCo handlers / Studio plugin (mujoco.studio)
```

## Run

- `python demos/flexible_setup.py` – print phone poses.
- `python demos/simple.py`, `demos/vibration_demo.py` – `MujocoHandler` with the passive viewer.
- `python demos/studio_demo.py [--scene 0|1|2] [--mode delta]` – MuJoCo Studio (web viewer)
  with the `TeleDexSim` / `TeleDexPanel` plugins; scene0: put the marker in the mug.
- `demos/studio_tabletask.py` needs the external `tabletask` package (not public here).

All of these wait for a phone to connect (QR code / `ip:port`).

## Architecture

- `teledex/main.py` – `Session`: WebSocket server (port 8888, `0.0.0.0`), JSON messages
  `{"position", "rotation" (sent transposed), "button", "toggle", "landmarks"...}`; hand pose
  (phone pose + `hand_offset` along z, 180 deg about z); `get_delta()` relative tracking with
  discontinuity rejection; `vibrate()` sends `{"vibrate": true, ...}` back to the phone;
  handlers (`update(session, data)`) and callbacks. Before listening it runs
  `lsof -t -i:<port>` and kills whatever holds the port.
- `teledex/handlers/mujoco.py` – `MujocoHandler.link_body/site/geom`: scale, origins,
  pre/post transforms, limits, button/toggle/vibrate callbacks.
- `teledex/studio.py` – MuJoCo Studio plugins: `TeleDexSim` (sim thread; drives the first mocap
  body, or any body by a spring-damper pull; absolute or delta mode; Toggle drives the
  `gripper` actuator) and `TeleDexPanel` (viewer thread: QR, status, live pose).
- `teledex/remote.py` – `Session(remote=True)`: UDP hole punching via STUN + the Cloudflare
  Worker in `signal/`, HMAC-signed packets. `teledex/web.py` – WebRTC for Android.

## Docker (replication)

`Dockerfile` (python:3.11-slim, mujoco 4.2.0 which ships `mujoco.studio`) runs
`docker/demo/run_demo.py`: a scripted WebSocket client replaces the phone and sends the app's
messages for a pick-and-place on `demos/scene0.xml`; `TeleDexSim`'s handlers are called with
Studio's `PostModelEvent`/`PreStepEvent` before every `mj_step`, without a viewer. It checks
message delivery, exact target tracking, the vibration command round trip and that the marker
ends in the mug, then prints `[demo] RESULT: PASS|FAIL`.

```bash
docker build -t osrr/omarrayyann__teledex:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void osrr/omarrayyann__teledex:demo
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void -e TELEDEX_MODE=delta osrr/omarrayyann__teledex:demo
```

`TELEDEX_DEMO_OUT=<dir>` keeps `trajectory_<mode>.csv` (commanded / mocap / TCP / marker).
