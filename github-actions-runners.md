# GitHub Actions Runners — Complete Guide

## What is a Runner?

A **runner** is just a **computer (or virtual machine) that runs your GitHub Actions jobs**. When you push code and a workflow triggers, GitHub needs *something* to actually execute your steps — that "something" is the runner.

Think of it like this:
> You write a recipe (workflow) → GitHub finds a chef (runner) → The chef cooks it (executes the steps)

---

## Two Types of Runners

### 1. 🟢 GitHub-Hosted Runners

GitHub **provides and manages** these machines for you. You don't set anything up.

| OS | Label to use in workflow |
|---|---|
| Ubuntu Linux | `ubuntu-latest`, `ubuntu-22.04` |
| Windows | `windows-latest`, `windows-2022` |
| macOS | `macos-latest`, `macos-14` |

**How to use one:**

```yaml
jobs:
  build:
    runs-on: ubuntu-latest  # ← This picks the runner
    steps:
      - run: echo "Hello!"
```

**Key facts:**
- Each job gets a **fresh, clean machine** — nothing carries over between jobs
- The machine is **thrown away** after the job finishes
- GitHub pays for the hardware; you pay per usage (free tier available)
- Comes pre-installed with common tools: Node, Python, Git, Docker, etc.

---

### 2. 🔵 Self-Hosted Runners

You **provide your own machine** — a laptop, a server, a cloud VM, anything. You install a small GitHub agent on it, and GitHub sends jobs to it.

**Why would you use this?**
- You need **more power** (more CPU/RAM than GitHub offers)
- You need **special hardware** (GPU for ML, ARM chips, etc.)
- Your job needs to access **internal company resources** (private databases, internal APIs)
- You want to **save money** on large teams (no per-minute billing)
- You need a **specific OS or software** not available on GitHub's runners

**How to set it up:**
1. Go to your repo → Settings → Actions → Runners → **"New self-hosted runner"**
2. GitHub gives you a script — run it on your machine
3. Use it in your workflow:

```yaml
jobs:
  build:
    runs-on: self-hosted  # ← Uses your machine
```

You can also add **labels** to target specific machines:

```yaml
runs-on: [self-hosted, linux, gpu]
```

---

## How a Runner Works — Step by Step

```
Your Code Push
      ↓
GitHub detects workflow trigger
      ↓
GitHub finds an available runner
      ↓
Runner downloads your repo code
      ↓
Runner executes each step one by one
      ↓
Runner reports results back to GitHub
      ↓
(GitHub-hosted) Machine is destroyed
```

---

## Runner Groups

You can organize self-hosted runners into **groups** to control access — e.g., "only the production repo can use the production runner."

---

## Parallel Jobs = Multiple Runners

If you have multiple jobs, **each job runs on its own separate runner in parallel**:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest   # Runner 1
    ...

  build:
    runs-on: ubuntu-latest   # Runner 2 (runs at the same time!)
    ...
```

---

## Key Differences at a Glance

| Feature | GitHub-Hosted | Self-Hosted |
|---|---|---|
| Setup | None needed | You install the agent |
| Maintenance | GitHub handles it | You handle it |
| Cost | Per-minute billing | Your infrastructure cost |
| Speed | Standard | Can be faster |
| Privacy | Code goes to GitHub's VM | Stays on your machine |
| Pre-installed tools | Many common tools | Only what you install |
| Persistence | Fresh every time | Can keep files between runs |

---

## Quick Tips

- 🔒 **Don't use self-hosted runners on public repos** — anyone could fork your repo and run malicious code on your machine
- ♻️ GitHub-hosted runners are **stateless** — if you need to share files between jobs, use **artifacts** or **caching**
- 💰 GitHub gives **2,000 free minutes/month** for private repos on the free plan (Linux minutes are cheaper than Windows/macOS)

---

## Example: Full Workflow Using a Runner

```yaml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest          # GitHub-hosted Linux runner

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test

  deploy:
    runs-on: self-hosted            # Your own machine
    needs: test                     # Only runs after test job passes

    steps:
      - name: Deploy to server
        run: ./deploy.sh
```

---

*Reference: [GitHub Actions Documentation](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)*
