# File System MCP

<p align="center">
  <img src="docs/img/cover.jpg" alt="File System MCP cover" width="560">
</p>

An MCP server for RAG over local files without uploading anything. Give it a rough parent folder and a file name; it finds the file, indexes it locally and answers questions from it.

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="File System MCP architecture" width="820">
</p>

The server exposes three tools: find a file under a folder, ingest documents (`.txt`, `.md`, `.pdf`) into ChromaDB, and retrieve the top 5 matching chunks.

## Quick start

```bash
git clone <repository>
cd MCP_File_System
uv init
uv venv
.\.venv\Scripts\activate
uv add "mcp[cli]" httpx chromadb open-clip-torch torch torchvision nltk Pillow
```

Claude Desktop config:

```json
{
  "mcpServers": {
    "mcp_file_system": {
      "command": "uv",
      "args": ["--directory", "/path/to/MCP_File_System", "run", "mcp_server.py"]
    }
  }
}
```

## Stack

FastMCP server, OpenCLIP embeddings, ChromaDB storage.
