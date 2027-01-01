# OpenCode in a sandbox on the GWDG HPC

How to run [OpenCode](https://opencode.ai) (an AI coding agent in your terminal) on the GWDG cluster, inside an Apptainer container, using the SAIA models from GWDG (free for us, data stays at GWDG).

Why the container: the agent can read, write and run things. Inside the sandbox it only sees the folder you start it from, not your whole `$HOME` or other projects. So if it does something dumb, the damage stays in that one folder.

This is adapted from the GWDG docs, which use Docker (we don't have Docker on the cluster, so Apptainer instead):
https://docs.ai.gwdg.de/en/user/ai-services/coco-ai/agentic_coding/index.html#opencode-in-a-sandboxed-container-recommended

---

## 0. Before you start

You need:
- an HPC account on the GWDG cluster (SCC)
- a SAIA API key (how to request one is in the GWDG AI docs: https://docs.ai.gwdg.de)

## 1. Write the container definition

Log in to the cluster (any login node works, I used `glogin12.hpc.gwdg.de`). Make a folder anywhere you like, e.g. in `$HOME`:

```bash
mkdir opencode-sandbox && cd opencode-sandbox
nano opencode-sandbox.def
```

Paste this in (also in this repo as [`opencode-sandbox.def`](opencode-sandbox.def)):

```
Bootstrap: docker
From: node:20-slim

%post
    # Python + git, for scripts and skills the agent runs (e.g. record-keeping needs git)
    apt-get update && apt-get install -y --no-install-recommends python3 git ca-certificates
    rm -rf /var/lib/apt/lists/*

    # Install OpenCode
    npm install -g @opencode/cli
    mkdir -p /workspace

%runscript
    exec opencode "$@"
```

It takes a small Node.js image, adds Python and git, installs OpenCode with npm, and makes `opencode` the thing that runs when you start the container.

Why Python and git: the base image has neither, and the agent can only use what's inside the container. Many skills/plugins ship helper scripts in Python, and some (like record-keeping) make git commits. `ca-certificates` is so git can talk to https remotes. Need something else (R, conda, ...)? Add it here and rebuild.

Note: `@opencode/cli` is the current package (2.x). If you see `opencode-ai` somewhere, that's the old 1.x package.

## 2. Build it

```bash
module load apptainer/1.4.3

apptainer build opencode-sandbox.sif opencode-sandbox.def

cp opencode-sandbox.sif $HOME
```

Takes a few minutes. You end up with one file, `opencode-sandbox.sif`, which is the whole container. The copy in `$HOME` is where the `run-opencode` shortcut (step 4) looks for it.

If `apptainer/1.4.3` is not there anymore, check `module avail apptainer` and take whatever version is there.

## 3. Test it

OpenCode needs somewhere to keep its own settings/history. We give it a separate fake home (`~/opencode-home`) so it doesn't touch your real one:

```bash
mkdir -p ~/opencode-home

apptainer run --containall \
  --home ~/opencode-home:/home/opencode \
  --bind "$PWD":/workspace --pwd /workspace \
  opencode-sandbox.sif
```

What these do:
- `--containall` → isolate the container from the host (no host `$HOME`, no host env variables, etc.)
- `--home ~/opencode-home:/home/opencode` → use the fake home
- `--bind "$PWD":/workspace` → the current folder is the only folder of yours the container can see
- `--pwd /workspace` → start inside it

If the OpenCode interface shows up, it works. It can't talk to any model yet, that's steps 4 and 5. Quit with `ctrl+c`.

Git inside the sandbox doesn't see your real `~/.gitconfig` (it uses the fake home), so tell it who you are once (in your normal terminal, not inside OpenCode), or commits fail with "Please tell me who you are":

```bash
git config --file ~/opencode-home/.gitconfig user.name "Your Name"
git config --file ~/opencode-home/.gitconfig user.email "you@example.org"
```

## 4. API key + shortcut

Typing that every time is annoying, so add an alias `run-opencode` to your `~/.bashrc`:

```bash
cd $HOME

sed -i '/alias run-opencode=/d' ~/.bashrc && cat >> ~/.bashrc << 'EOF'
alias run-opencode='APPTAINERENV_SAIA_API_KEY="$SAIA_API_KEY" apptainer run --containall --home "$HOME/opencode-home":/home/opencode --bind "$PWD":/workspace --pwd /workspace "$HOME/opencode-sandbox.sif"'
EOF
```

(the `sed` part removes an old version of the alias first, so you can rerun this safely)

Because of `--containall`, your env variables don't go into the container. The `APPTAINERENV_SAIA_API_KEY=...` part passes just the API key in, nothing else.

Now put your key in `~/.bashrc`:

```bash
nano ~/.bashrc
# add this line:
export SAIA_API_KEY='your-real-key-here'
```

then

```bash
source ~/.bashrc
```

The key is personal, don't share it or put it in any file you commit to git.

## 5. Project config (`opencode.json`)

OpenCode needs to know about the SAIA models. Inside the sandbox it can't see any global config, so **every project needs its own `opencode.json`** in the project folder (the folder you run `run-opencode` from).

Based on the GWDG docs (https://docs.ai.gwdg.de/en/user/ai-services/coco-ai/agentic_coding/index.html#create-the-project-config), also in this repo as [`opencode.json`](opencode.json):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "saia/mistral-large-4-1t-a52b",
  "provider": {
    "saia": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "SAIA",
      "options": {
        "baseURL": "https://chat-ai.academiccloud.de/v1",
        "apiKey": "{env:SAIA_API_KEY}"
      },
      "models": {
        "mistral-large-4-1t-a52b": {
          "name": "Mistral Large 4 (SAIA)"
        },
        "gemma-4-31b-it": {
          "name": "Gemma 4 31B (SAIA)"
        },
        "qwen3-coder-next": {
          "name": "Qwen3 Coder Next (SAIA)"
        },
        "glm-5.3": {
          "name": "GLM 5.3 (SAIA)"
        }
      }
    }
  }
}
```

The key is not written in the file, `{env:SAIA_API_KEY}` reads it from the variable we passed in step 4, so the file is safe to share/commit.

Which models:
- **Mistral Large 4** (default, set by `"model"`) → the biggest model in the list, good all-rounder
- **Qwen3 Coder Next** and **GLM 5.3** → made specifically for agent-style coding (editing files, running tools), worth trying if the default struggles
- **Gemma 4 31B** → smaller and faster, ok for quick/simple stuff

Switch between them with `/models` in OpenCode. Try the same task on a couple of them and see what works for you. Whichever you use, review what the agent writes.

Claude and GPT are listed on SAIA as "external models", but SAIA API keys only work with the internal models (for now), so they can't be used here.

The model names have to match SAIA's model list exactly. Models change over time, check the list on the SAIA page if one stops working.

## 6. Use it

```bash
module load apptainer/1.4.3    # needed every time you log in
cd /path/to/your/project
# make sure opencode.json is in here
run-opencode
```

Pick a SAIA model in OpenCode (`/models`) and go.

Modules are not kept between logins, so you have to load apptainer again every new session. If you don't want to think about it, add `module load apptainer/1.4.3` to your `~/.bashrc`.

## Troubleshooting

- **`run-opencode: command not found`** → `source ~/.bashrc`, or log out and back in.
- **can't reach the model / auth error** → is `SAIA_API_KEY` set? check with `echo $SAIA_API_KEY`. Also check `opencode.json` is in the folder you started from.
- **`apptainer: command not found`** → `module load apptainer/1.4.3` (or add it to `~/.bashrc`).
- **want a newer OpenCode version** → rebuild the `.sif` (steps 1–2).
