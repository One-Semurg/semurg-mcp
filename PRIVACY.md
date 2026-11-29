# Privacy: what Semurg memory keeps, where, and how to remove it

This page covers the Semurg node you install and the plugins and connection files in this repository.
A hosted Semurg memory service does not exist yet. It will have its own policy before it opens.

## Where your memory is kept

On your own Semurg node: the machine you installed it on, at the address your assistant connects to (by default `127.0.0.1`, the same
machine). Semurg the company does not receive your memory, your prompts or your token.

## What your node sends to Semurg

Your node contacts one.semurg.io for four things. None of them sends your memory.

1. Its licence (below).
2. The signed list of what the Marketplace offers, when the node installs a model, or when you browse the Marketplace or ask for an
   update. It is a plain download.
3. Model files, only if you agreed when you installed (the installer asks once; `SEMURG_MODELS_AUTO=0` in the node's environment means
   no model is downloaded). Plain downloads.
4. Updates, only when you ask (from the admin page, the API or `semurg update`).

Like any web request, each one shows your network address.

### The licence call

- **What it sends:** a fingerprint of the machine (the first 16 hexadecimal characters of a SHA-256 hash of the machine's id, so the key
  works only on this machine), the kind of key asked for (the free key for a first node), and, only on a node installed before the
  current offer, that fact. If you set `SEMURG_LICENCE_LABEL`, that name is sent too.
- **When:** at start, until the machine holds its key. Then a minute later while the key is being issued, an hour later if the licence
  server could not be reached, or six hours later if your network address reached its daily limit. It stops once the machine holds its key.
- **What it never sends:** your memory, your prompts, your memory spaces, your token or anything stored on the node.
- **Turn it off:** set `SEMURG_LICENCE_CLAIM=0` in the node's environment. To license a machine with no internet access, run
  `semurg licence fingerprint` on it, claim the key from a connected machine, then `semurg licence install` it.

## What is kept, and when

The plugins and connection files in this repository run no program and keep nothing by themselves. Your node keeps only what your
assistant stores on purpose with `memory_remember` (text, facts, files), usually because you asked it to remember something; every such
call is visible in your assistant. To stop it, ask your assistant not to store, or remove the connection.

Your sessions (your prompts and the assistant's replies) are not kept. If session keeping is offered later, it will be off until you
switch it on.

## Removing memory

- One item: ask your assistant to forget it (`memory_forget`).
- Everything: uninstall the node. Its data directory is on your machine and is yours to delete.

## Not yet

- Memory is not encrypted at rest on the node.
- The node's main token reaches all of its memory: give each agent its own agent token instead, limited to reading or writing and to the
  memory spaces you name.
- Do not store customer data, secrets or other people's personal data in it yet.

## Contact

https://one.semurg.io/contact
