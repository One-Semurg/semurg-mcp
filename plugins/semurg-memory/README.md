# Semurg memory for Claude Code and Cursor

A memory your AI agents keep: cites its source, says when it does not know.

This plugin adds one MCP server entry, your own Semurg node, and a skill that tells the assistant when to remember, ask and forget. It
runs no program and keeps nothing by itself: the assistant stores something only when it calls a memory tool, and you see every call.
Your sessions (your prompts and the assistant's replies) are not kept. If session keeping is offered later, it will be off until you
switch it on.

What you remember is sent only to the address you enter: your own Semurg node (a fresh node answers at http://127.0.0.1:4000 on the same
machine). Nothing is sent to Semurg. Install the node first: `curl -fsSL https://one.semurg.io/install/coding-agents | sudo bash`. The plugin asks for
your node's address, a token, and a memory space. You can give it an agent token limited to the spaces it may use instead of the node's
main token.

Semurg is disk-based: your data lives on NVMe drives, and RAM is a bounded cache, so you need far less RAM for the same work.

Install in Claude Code: `/plugin marketplace add One-Semurg/semurg-mcp`, then `/plugin install semurg-memory@semurg`.

Not for customer data or secrets yet: stored data is not encrypted at rest.

Privacy: https://one.semurg.io/privacy · Support: https://one.semurg.io/contact
