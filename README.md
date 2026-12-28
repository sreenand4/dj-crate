# Crate Slack bot

Message it a song name. It finds the track, has it downloaded, and files the MP3 into a genre folder in Google Cloud Storage. It can also export the whole library as a zip.

It runs on Cloud Run as `crate` and uses Claude to choose what to do (`src/agent.ts`, `src/tools/`).

**Downloads still go to the old Dell server.** The newer download service, [crate-dl-service](https://github.com/sreenand4/crate-dl-service), saves songs to its own library and gives a different reply, so changing `CRATE_DL_URL` alone won't move the bot over.

## Run

```bash
npm install
npm run dev
```

Settings, from `.env` locally and Secret Manager when live: `ANTHROPIC_API_KEY`, `SLACK_BOT_TOKEN`, `SLACK_SIGNING_SECRET`, `BRAVE_SEARCH_KEY`, `YT_DATA`, `GCP_ID`, `GOOGLE_APPLICATION_CREDENTIALS`, `CRATE_DL_URL`, `CRATE_DL_SECRET`.

## Deploy

```bash
IMAGE=us-central1-docker.pkg.dev/dj-crate-backend/dj-agent/crate:latest
docker buildx build --platform linux/amd64 --push -t "$IMAGE" .
gcloud run services update crate --project=dj-crate-backend --region=us-central1 --image="$IMAGE"
```

## The Dell

It runs the old version of crate-dl under PM2, with Chrome (for YouTube cookies) and ngrok (its public address).

- **Status and logs:** `pm2 status`, `pm2 logs crate-dl`
- **Not running after a reboot:** `pm2 resurrect`
- **Downloads failing:** `sudo yt-dlp -U`, then `pm2 restart crate-dl`
- **YouTube asks to sign in:** connect with `ssh -X`, run `google-chrome --user-data-dir=$HOME/chrome-profile --no-sandbox`, sign in, close it, then `pm2 restart chrome crate-dl`
- **Don't run `git pull` there.** Newer versions of crate-dl don't work with this bot.
