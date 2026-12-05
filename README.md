English | [繁體中文](README.zh-TW.md)

# AutoCtrl

A natural-language ROS 2 robot-car controller **built specifically for the Automation 2026 exhibition demo**.

AutoCtrl runs on NVIDIA DGX Spark and controls a WHEELTEC robot car through ROS 2 and a Zenoh bridge. It is independent of JenAI, and can later be called by JenAI through `/autoctrl/command`.

![AutoCtrl PixPet](assets/pixpet-dachshund.png)

## Features

- Understands forward, backward, left, right and stop commands in Traditional Chinese and common English
- Read-only natural-language queries for ROS topics, current odom position, battery voltage and digital-twin sync error
- Built-in ROS 2 teaching RAG backed by official sources, explaining QoS, tf2, Domain ID, Zenoh and the Isaac Sim bridge
- Common commands take a deterministic fast path; other natural language is interpreted by a local `qwen3.6:35b`
- When no distance or angle is given, the car keeps moving until a stop command is received
- Supports Ackermann steering, set distances and set angles
- Codex-style Traditional Chinese CLI with a high-fidelity PixPet splash screen
- Runs `/doctor` automatically on start; the CLI still opens if the car is not powered on yet, and you can re-check manually at any time
- Type `/` to pick slash commands with the arrow keys; otherwise the arrow keys recall command history
- `/exit` publishes zero velocity and leaves the CLI safely
- A single `Ctrl-C` publishes zero velocity and exits safely
- Robot namespace defaults to `/small` and can be changed through ROS 2 parameters for other deployments
- Capabilities are extended through a Skill Registry, allow policies and external providers; view them with `/skills`
- Keeps integration hooks for later work through ROS 2 topics and parameters

## System role

```text
Natural language
   ↓
AutoCtrl (DGX Spark + Qwen)
   ↓
ROS 2 / Zenoh bridge
   ↓
WHEELTEC robot car
```

The LLM only interprets commands and produces structured motion intents or read-only status queries. Actual velocity publishing, odometry checks, ROS data reads and the stop sequence are handled by deterministic code.

## Automation 2026 demo status

The control features and CLI of the demo version are frozen. If a command cannot be parsed, no motion is produced, and zero velocity is published on exit. Before operating at the exhibition, still lift the wheels or make sure the surroundings are clear, then test stop, forward, backward and turning in that order.

For deployment requirements, environment setup, car-side preparation, one-command start, ROS 2 topics, parameter tuning and testing, see:

**[Automation 2026 setup and operation manual](docs/SETUP.md)** (Traditional Chinese)

The scope, sources and safety boundaries of ROS 2 teaching Q&A are in **[ROS 2 knowledge RAG](docs/ROS2_KNOWLEDGE_RAG.md)**; external capability packages are in **[External skill extensions](docs/EXTERNAL_SKILLS.md)**.

The same `autoctrl` command also sets up an Isaac Sim digital-twin channel, sending each command to both the real car and the `/sim` virtual car, and `/twin` shows the relative displacement and heading error. See **[Digital-twin mode](docs/DIGITAL_TWIN.md)** for setup.

## Paper and reproducibility

Automation 2026 reference artifact:

- [Evaluation reproduction guide](docs/EVALUATION.md)
- [Guarded Hybrid design spec](docs/GUARD_DESIGN.md)
- [Full reproducibility and evidence limits](docs/REPRODUCIBILITY.md)
- [Isaac Sim semantic-to-motion integration evaluation](docs/ISAAC_EVALUATION.md)
- [320-sentence bilingual evaluation corpus](tests/corpus/commands_320.csv)
- [Automation 2026 official benchmark CSV, per-sentence predictions and metadata](artifacts/automation2026-eval-v1)
- [Isaac Sim 60-trial semantic-to-motion reference artifact](artifacts/isaac-semantic-60-v1)
- [MacBook paper-work handoff](docs/MACBOOK_HANDOFF.md)

The official benchmark tests text parsing only: it does not import ROS, create publishers, or publish `/cmd_vel`.

## License

Copyright 2026 rennn0223

Licensed under the [Apache License 2.0](LICENSE).
