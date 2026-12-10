English | [简体中文](./README_CN.md)

# Love in ZJU (爱在浙大)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![JavaScript](https://img.shields.io/badge/JavaScript-ESM-F7DF1E?logo=javascript&logoColor=black)](./package.json)
[![uni-app](https://img.shields.io/badge/uni--app-H5%20%2B%20WeChat-2CA5E0)](./frontend/package.json)

A couple app for Zhejiang University students: uni-app (H5 + WeChat mini program) frontend with an Express/PostgreSQL backend—countdowns, shared tasks, AI fortune/match/companion, pet raising, memories, and a points house.

## Quickstart

Backend:

```bash
cd server
cp .env.example .env   # fill DATABASE_URL, JWT_SECRET, AI keys, optional S3
npm install
node index.js          # default PORT 3000
```

Frontend (H5):

```bash
cd frontend
npm install
npm run dev:h5
```

In H5 mode, requests use relative paths to the current origin. From the repo root you can also `npm run build` (builds H5) and `npm start` (`node server/index.js`). After `npm run build:h5`, the backend can serve `frontend/dist/build/h5/` as static files.

## Features

| Module | Notes |
|------|------|
| Auth | JWT login/register, couple bind via invite code |
| Countdown | anniversaries / custom timers |
| Daily tasks | shared tasks with points |
| AI fortune | daily fortune via AI gateway |
| Match test | couple quiz + AI analysis |
| AI companion | chat with configurable characters |
| Pet | shared virtual pet |
| Memories | photo/text keepsakes |
| House | daily check-in points + cosmetics |

## Environment (`server/.env`)

Copy from `server/.env.example`. Key variables:

```env
DATABASE_URL=postgresql://user:pass@host:5432/dbname
JWT_SECRET=your-random-secret-here

# AI gateway (OpenAI-compatible preferred; Anthropic as fallback)
OPENAI_API_KEY=your_openai_api_key_here
# OPENAI_BASE_URL=https://api.openai.com
# OPENAI_MODEL=gpt-4o-mini
# ANTHROPIC_API_KEY=sk-ant-...
# ANTHROPIC_BASE_URL=https://api.anthropic.com
# ANTHROPIC_AUTH_TOKEN=your-token

# Optional S3-compatible image storage (e.g. Tencent COS)
S3_ENDPOINT=https://cos.ap-guangzhou.myqcloud.com
S3_BUCKET=your-bucket-name
AWS_ACCESS_KEY_ID=your-secret-id
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_REGION=ap-guangzhou
S3_KEY_PREFIX=love-in-zju/
S3_PUBLIC_BASE_URL=https://your-bucket.cos.ap-guangzhou.myqcloud.com

PORT=3000
HOST=0.0.0.0
```

## Layout

```
love-in-zju/
├── frontend/          # uni-app source (pages, TabBar, request utils)
├── server/            # Express entry, db, AI, pets, quizzes, S3 upload
├── WECHAT.md          # WeChat mini-program publish guide
└── package.json       # root scripts + shared backend deps
```

## Deploy notes

- Full-stack: build H5, deploy with PostgreSQL, start `node server/index.js`, set all env vars.
- Split: host `frontend/dist/build/h5/` separately; point mini-program / non-H5 API base in `frontend/src/utils/request.js`.
- WeChat: see [WECHAT.md](./WECHAT.md)—set AppID in `frontend/src/manifest.json`, HTTPS API host for non-H5, then `npm run build:mp-weixin`.

## Stack

| Layer | Tech |
|----|------|
| Frontend | uni-app 3 + Vue 3, Vite |
| Backend | Express 4 (ESM) |
| Database | PostgreSQL (`pg`); `@electric-sql/pglite` also listed in root deps |
| Auth | JWT + bcryptjs |
| AI | OpenAI-compatible and/or Anthropic |
| Images | S3-compatible (`@aws-sdk/client-s3`) + multer |

## License

MIT. See [LICENSE](./LICENSE).
