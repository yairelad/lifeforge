# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends git curl ca-certificates python3 make g++ && rm -rf /var/lib/apt/lists/*
RUN corepack enable
WORKDIR /lifeforge
COPY . .
RUN pnpm install --frozen-lockfile
RUN cd /lifeforge/apps/api && pnpm run build
RUN mkdir -p /lifeforge/modules
RUN cd /tmp && npm pack @img/sharp-linux-x64@0.33.5 --silent && D=/lifeforge/node_modules/.pnpm/sharp@0.33.5/node_modules/@img/sharp-linux-x64 && mkdir -p $D && tar -xzf /tmp/img-sharp-linux-x64-0.33.5.tgz -C $D --strip-components=1 && node -e "require('/lifeforge/node_modules/.pnpm/sharp@0.33.5/node_modules/sharp'); console.log('SHARP_OK')" 2>&1 | cut -c1-300
ENV NODE_ENV=production
EXPOSE 3636
WORKDIR /lifeforge/apps/api
CMD ["sh", "-c", "node dist/server.js > /tmp/o.log 2>&1; echo EXIT=$?; grep -n -i -E 'error|cannot|failed|throw' /tmp/o.log | cut -c1-400 | head -30; tail -n 5 /tmp/o.log | cut -c1-400; exit 1"]
