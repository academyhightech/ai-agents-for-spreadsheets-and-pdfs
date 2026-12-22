# Instructor setup

Tested engine: n8n 3.6.8, Docker Desktop on Windows and local Ollama with qwen3.5:9b. The exercises require a local environment.

1. Start Docker Desktop and Ollama. If the model is missing, run `ollama pull qwen3.5:9b` in a terminal. Confirm it appears in `ollama list`. Allow time for the first model load.
2. From the extracted folder containing compose.yaml, run `docker compose config --quiet`, then `docker compose up -d`. The editor is available only on this computer at http://localhost:5698. Keep the extracted folder in place while the editor is running. The local editor state persists in a dedicated Docker volume.
3. Open the editor locally and complete the local owner setup if prompted. Use the editor's workflow file import for the two supplied JSON files. The Ollama node calls http://host.docker.internal:11434/api/generate from Docker Desktop. No credentials or API keys belong in the workflow.
4. Start with no PDF in Practice/Archive. Check the expected outcomes in START-HERE.md. To reset, use a fresh extracted copy. If the editor is still running, stop it before changing folders.
5. When finished, run `docker compose down` from the same folder. This leaves the local editor volume intact.

If port 5698 is already in use or the host model cannot be reached, stop and ask the instructor. Keep the editor on loopback. Never expose Ollama or the editor publicly for this exercise.

