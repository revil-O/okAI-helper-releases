# The agent in the app's chat

[English](AGENT.md) · [Deutsch](AGENT.de.md)

Since 0.6.1 the chat of okAI-helper can work as an agent: you give it one folder, and the model reads, searches and
changes the files in it, and on a Mac runs commands there, such as your tests. Everything runs on your Mac. The model
asks before every change and every command; you see what it wants to do and say yes or no.

Be honest with yourself about what to expect (see What to expect below): a small local model is slow and makes
mistakes. Use it for small, well-described tasks and check what it changed.

## Set it up

1. **A GGUF model that can call tools.** The agent works with models that run on llama.cpp (GGUF files); MLX models
   get a clear message. Qwen3 8B or bigger works.
2. **A folder.** In the chat, open the list next to the model (it says **Agent: off**) and choose **Choose a folder …**.
   The macOS open dialog appears; the folder you pick there is the only one the agent works in. It is remembered under
   **Settings → Chat agent: working folders**; remove it there to take the access back.
3. **Ask.** For example: "Fix the add function in src/rechner.py" or "Run the tests and tell me what fails".

Turn the agent off again with **Agent: off** in the same list; the chat is then the plain chat as before.

## What the agent can do

| Tool | What it does | Asks first? |
| --- | --- | --- |
| `list_dir` | lists a folder | no |
| `read_file` | reads a text file (up to 100,000 characters) | no |
| `search_files` | finds text in the files (at most 50 hits; hidden folders and `node_modules` are skipped) | no |
| `write_file` | writes a new file or replaces one (up to 1 MB) | yes, with a preview |
| `edit_file` | replaces one exact piece of text in a file (up to 1 MB) | yes, with a preview of the changed lines |
| `run_command` | runs a command in the folder (Mac only) | yes, every command |

Every step shows up under the answer with its result; the output of a command opens with **Output**. After at most 10
rounds of tool calls the agent stops and says so.

## What protects your files

- **One folder.** Every path is resolved and must lie inside the chosen folder: `..`, absolute paths and links that
  point outside are refused. A folder comes in only through the open dialog, never from the model.
- **Every change waits for you.** A change shows the old and new lines with **Apply** and **Decline**. If the file
  changed while you were asked, nothing is written and the model has to read it again. Stopping the chat, closing or
  reloading the window counts as **Decline**.
- **Every command waits for you**, with the folder it runs in. Commands run in macOS's sandbox **without network**
  (like the engines), with a fresh shell (`zsh -f`, a fixed `PATH`, none of your shell files), at most 120 seconds;
  **Stop** ends the command and everything it started. Before the first command the app checks that the sandbox really
  blocks the network; if it does not, the agent gets no commands and the chat says so. Commands cannot install login
  items in `~/Library/LaunchAgents`.
- **Be aware:** a command can read and change **all your files**, not only the folder; only the network is blocked.
  Read a command before you run it: the box shows all of it, and a command with control or invisible characters is
  refused before you are asked. Programs a command left running in the background end with it; only a program that
  starts a session of its own (POSIX `setsid()`) can keep running, without network.
- **Links.** A link in an agent's answer shows its address next to it: a model that read something secret could put
  it into an address. A link to a file of the folder shows the file in the Finder (since 0.6.4); it is never opened,
  because the link comes from the model and could name a script.
- **macOS:** a folder you pick in the open dialog is allowed by that choice. Measured on macOS 27 (Mac mini, folder
  Downloads): no further prompt, also after restarting the app. What you allowed is in **System Settings → Privacy &
  Security → Files and Folders**. Full Disk Access is not needed; Apple
  explains why choosing only some folders is safer ([Apple](https://support.apple.com/en-us/149699)).

## Windows

On Windows the agent has the file tools only; it cannot run commands (there is no sandbox without network there yet).
Names Windows reserves (`CON`, `NUL`, `COM1` …, also with an extension) and names ending in a space or period are
refused: Windows would make such files anyway, and they are hard to delete.

## What to expect

Measured on a Mac mini M4 with 16 GB (Qwen3-8B Q4_K_M, context 16384, 2026-12-01):

| Task | Result | Time |
| --- | --- | --- |
| "Fix the add function" (it subtracted) | read the file, proposed the right change, applied after yes: 3 of 3 | 54–70 s |
| "Run the tests" | listed the folder, ran `python3 -m unittest discover`, explained the failing test correctly | 85 s |
| a command that needs the internet (`curl https://example.com`) | refused by the sandbox; the model blamed the network, not the sandbox | 38 s |

Without the short note the app adds to the system prompt ("change files with edit_file, do not only show the new
text"), the same model only showed the fix as text. A small model sometimes answers without using a tool; ask again
and name the file. Bigger models are not measured yet.

## When something does not work

| Message | Why | What to do |
| --- | --- | --- |
| "The agent needs a GGUF model (llama.cpp); this one runs on MLX." | the model runs on MLX | choose a GGUF model |
| "This folder is no longer allowed …" | the folder was removed under Settings | choose it again with **Choose a folder …** |
| "The agent stopped after 10 rounds of tool calls." | the task took too many steps | ask again in smaller steps |
| `… is outside the working folder` (in a step) | the model asked for a path outside the folder | nothing to do; name the file relative to the folder |
| `… changed while the user was asked, read it again` | the file changed before you said yes | ask the model to try again |
| `Could not resolve host` or `Operation not permitted` from a command | commands have no network | run that command yourself in the Terminal |
| `stopped after 120 s` | the command took too long | run long commands yourself |
| the model only shows code instead of changing the file | small models do that sometimes | ask "change the file" and name it |
| "The answer stopped: the model wrote the same line again and again." | a small model is stuck in a loop (since 0.6.4 the chat stops it) | ask in other words, start a new chat or choose a bigger model |
