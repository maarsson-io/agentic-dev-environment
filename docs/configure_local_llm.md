# Configure Local LLMs

This integration is optional. Local models may be useful for experimentation and selected development tasks, but their coding and tool-use capabilities vary considerably.

In this example, [Ollama](https://ollama.com/) is already installed and running on the **macOS host** to take advantage of Apple Silicon hardware, while Oh My Pi (OMP) runs inside the Ubuntu VM and connects to Ollama over HTTP.

## Connect the VM to Ollama

Ollama listens on `127.0.0.1:11434` by default, which is not directly accessible from the VM.

A safer approach is to keep Ollama bound to the host's loopback interface and establish a reverse SSH tunnel from the macOS host:

```bash
ssh -N -o ExitOnForwardFailure=yes -R 127.0.0.1:11434:127.0.0.1:11434 uvm
```

Keep this connection running while using local models.

Inside the VM, verify connectivity:

```bash
curl http://127.0.0.1:11434/api/tags
```

OMP supports automatic Ollama model discovery. With the tunnel active, it can use the default Ollama endpoint without additional provider configuration.

Start OMP and select an available Ollama model.

## Security Considerations

- Keep Ollama bound to the host's loopback interface rather than exposing it to the local network.
- The reverse SSH tunnel exposes only the selected Ollama port to the VM.
- Ollama's local API does not require authentication by default. Processes inside the VM that can reach the forwarded port may use it, including model management operations such as downloading or deleting models.
- Prompts and project content are processed on the host, so the host is not completely isolated from agent-controlled data.
- Local inference does not automatically make the entire agent workflow offline or private. Other tools and integrations may still communicate with external services.

> [!IMPORTANT]
> The tunnel provides access to a specific host service, not a general-purpose security boundary. Enable it only when local inference is needed and close it afterward.

---

<table>
  <tr>
    <td align="left"><a href="configure_mcp.md">&larr; Configure MCP Integrations</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="backup_restore.md">Back Up and Restore the VM &rarr;</a></td>
  </tr>
</table>
