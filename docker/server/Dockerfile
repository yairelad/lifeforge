# syntax=docker/dockerfile:1
FROM node:22-alpine
RUN apk add --no-cache git curl python3 make g++
RUN corepack enable
WORKDIR /lifeforge
COPY . .
RUN pnpm install --frozen-lockfile
RUN cd /lifeforge/apps/api && pnpm run build
RUN mkdir -p /lifeforge/modules
ENV NODE_ENV=production
EXPOSE 3636
WORKDIR /lifeforge/apps/api
CMD ["node", "dist/server.js"]
