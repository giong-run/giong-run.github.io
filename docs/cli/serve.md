# giong serve and giong gateway

> giong 1.6.24 · https://giong.run/docs/cli/serve/ · source: https://github.com/giong-run/Giong/blob/v1.6.24/giong-cli/README.md#giong-serve-and-giong-gateway

```sh
giong serve <model> [--engine llama.cpp|ollama|mlx|vllm|sglang] [--port 4000]
giong gateway [--config gateway.json] [--listen 127.0.0.1:4000]
```

OpenAI's API (`/v1/chat/completions`, `/v1/completions`, `/v1/models`) and Anthropic's (`/v1/messages`) in front of local model engines, from [giong-gateway](https://giong.run/docs/giong-gateway.md). `giong serve` runs one model on 127.0.0.1: a `.gguf` file (llama.cpp's `llama-server`), a Hugging Face id (MLX's `mlx_lm.server` on macOS, else `llama-server -hf`, else `vllm serve`; a GGUF repository or an MLX one goes to its engine) or an Ollama name such as `qwen3:8b` (the Ollama server already running, else `ollama serve`). The engine starts on the first request and stops with the gateway; an engine that is not installed is `GIONG-E4414`, with the command that installs it. `giong gateway` serves the models of a configuration file. Both run the `giong-gateway` command with the same words, so it needs `cargo install giong-gateway` (`GIONG-E5099` without it); neither is a `giong mcp` tool, as both serve until stopped.
