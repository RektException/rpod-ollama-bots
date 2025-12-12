# rpod-ollama-bots

RunPod Pod bring-up + Ollama serving for GGUF models (llama.cpp ecosystem).

Workflow goal:

- Launch A5000 Pod (on-demand)
- SSH in
- Install/start Ollama
- Transfer GGUF from local LM Studio cache
- Access via SSH tunnel from Arch (later Termux/Android)

Primary local GGUF:

- /home/rekt/.lmstudio/models/reedmayhew/claude-3.7-sonnet-reasoning-gemma3-12B/claude-3.7-sonnet-reasoning-gemma3-12B.Q8_0.gguf
