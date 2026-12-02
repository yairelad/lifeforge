# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends git curl ca-certificates python3 make g++ && rm -rf /var/lib/apt/lists/*
RUN corepack enable
WORKDIR /lifeforge
COPY . .
RUN pnpm install --frozen-lockfile
ARG DATABASE_URL
ENV VITE_API_HOST=/api
RUN pnpm forge modules install lifeforge--calendar lifeforge--todo-list lifeforge--idea-box lifeforge--pomodoro-timer lifeforge--wallet lifeforge--wishlist
RUN cd /lifeforge/apps/api && pnpm run build
RUN mkdir -p /lifeforge/modules
RUN cd /tmp && F=$(npm pack @img/sharp-linux-x64@0.33.5 --silent) && D=/lifeforge/node_modules/@img/sharp-linux-x64 && mkdir -p $D && tar -xzf /tmp/$F -C $D --strip-components=1 && G=$(npm pack @img/sharp-libvips-linux-x64@1.0.4 --silent) && E=/lifeforge/node_modules/@img/sharp-libvips-linux-x64 && mkdir -p $E && tar -xzf /tmp/$G -C $E --strip-components=1
RUN pnpm db:push
ENV NODE_ENV=production
EXPOSE 3636
WORKDIR /lifeforge/apps/api
CMD ["node", "dist/server.js"]
