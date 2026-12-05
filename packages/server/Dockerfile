FROM node:24.22.3-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./
COPY packages/server/package.json ./packages/server/
COPY packages/client/package.json ./packages/client/
RUN npm ci

COPY src/ ./src/
COPY packages/server/ ./packages/server/
RUN npm run build --workspace=packages/server

FROM node:24.22.3-alpine
WORKDIR /app

COPY package.json package-lock.json ./
COPY packages/server/package.json ./packages/server/
COPY packages/client/package.json ./packages/client/
RUN npm ci --omit=dev
COPY --from=builder /app/packages/server/dist/server.js ./packages/server/dist/server.js

EXPOSE 3001
ENV PORT=3001
CMD ["node", "packages/server/dist/server.js"]
