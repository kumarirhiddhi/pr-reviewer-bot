# 🤖 PR Reviewer Bot

A GitHub App that automatically reviews pull requests. When a PR is opened or updated, it:

- posts **one summary comment** that updates on every push (no spam)
- leaves **inline comments** on specific lines for bugs, security issues and risky code
- skips lockfiles, minified files, images and deleted files
- never repeats a comment on a line it already reviewed

Comments come from the app's own bot identity, not a personal account.

## Demo

![Inline review comments posted by the bot](docs/demo-inline.png)

## How it works

```
PR opened/updated → GitHub webhook → FastAPI (signature verified)
        → fetch changed files with the app's short-lived token
        → number each diff line → LLM (Groq) returns JSON
        → validate every comment against real diff lines
        → post inline review + update the summary comment
```

## Stack

- **FastAPI** for the webhook server
- **GitHub App** (JWT login, short-lived installation tokens, HMAC webhook verification)
- **Groq** LLM API for the review
- **Render** for hosting

## Design notes

- The model must answer in JSON, and every comment is checked against line numbers that actually exist in the diff, so a hallucinated line never breaks the review.
- Diffs are treated as data: the prompt tells the model to ignore instructions hidden inside code.
- Reviews run as a background task so the webhook responds instantly.
- Large PRs are trimmed per file and in total to stay inside token limits.

## Run it yourself

1. Create a GitHub App with **Pull requests: Read & write**, **Contents: Read**, subscribed to the **Pull request** event, and set a webhook secret.
2. Generate a private key and install the app on a repo.
3. Create a Groq API key.
4. Clone and install:

```bash
git clone https://github.com/kumarirhiddhi/pr-reviewer-bot.git
cd pr-reviewer-bot
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

5. Create `.env` (never commit it):

```
GITHUB_WEBHOOK_SECRET=...
GITHUB_APP_ID=...
GITHUB_PRIVATE_KEY_PATH=private-key.pem
GROQ_API_KEY=...
```

6. Start the server and expose it (for local testing, e.g. with ngrok):

```bash
python -m uvicorn main:app --port 8001
ngrok http 8001
```

7. Set the app's webhook URL to `https://<your-url>/webhook`.

For deployment, set the same variables on your host, with the key contents in `GITHUB_PRIVATE_KEY` instead of a file path.

## Roadmap

- Per-repo config file (ignore patterns, strictness)
- Review only changed hunks for very large PRs
- Test coverage suggestions
