# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends git curl ca-certificates python3 make g++ && rm -rf /var/lib/apt/lists/*
RUN corepack enable
WORKDIR /lifeforge
COPY . .
RUN pnpm install --frozen-lockfile
RUN cd /lifeforge/apps/api && pnpm run build
RUN mkdir -p /lifeforge/modules
ENV NODE_ENV=production
EXPOSE 3636
WORKDIR /lifeforge/apps/api
CMD ["sh", "-c", "node dist/server.js 2>&1 | cut -c1-300; exit 1"]
