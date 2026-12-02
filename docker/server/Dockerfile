# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends git curl ca-certificates python3 make g++ && rm -rf /var/lib/apt/lists/*
RUN corepack enable
WORKDIR /lifeforge
COPY . .
RUN pnpm install --frozen-lockfile
RUN cd /lifeforge/apps/api && pnpm run build
RUN mkdir -p /lifeforge/modules
RUN cd /tmp && F=$(npm pack @img/sharp-linux-x64@0.33.5 --silent) && D=/lifeforge/node_modules/.pnpm/sharp@0.33.5/node_modules/@img/sharp-linux-x64 && rm -rf $D && mkdir -p $D && tar -xzf /tmp/$F -C $D --strip-components=1 && G=$(npm pack @img/sharp-libvips-linux-x64@1.0.4 --silent) && E=/lifeforge/node_modules/.pnpm/sharp@0.33.5/node_modules/@img/sharp-libvips-linux-x64 && rm -rf $E && mkdir -p $E && tar -xzf /tmp/$G -C $E --strip-components=1 && node -e "require('/lifeforge/node_modules/.pnpm/sharp@0.33.5/node_modules/sharp'); console.log('SHARP_OK')"
ENV NODE_ENV=production
EXPOSE 3636
WORKDIR /lifeforge/apps/api
CMD ["sh", "-c", "ls -l /lifeforge/apps/api/node_modules/ | grep sharp; node -e \"try{require('sharp');console.log('RT_OK')}catch(e){console.log(String(e.message).slice(0,600))}\"; node dist/server.js > /tmp/o.log 2>&1; echo EXIT=$?; head -c 1500 /tmp/o.log | cut -c1-200; exit 1"]
