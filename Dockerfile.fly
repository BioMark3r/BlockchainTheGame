# Single-container Fly.io build.
# Stage 1 builds the React client; Stage 2 runs the Node server which serves
# both the WebSocket/API and the compiled static files.

# --- Build the React client ---
FROM node:20-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./
COPY packages/server/package.json ./packages/server/
COPY packages/client/package.json ./packages/client/

RUN npm ci

COPY src/ ./src/
COPY packages/client/ ./packages/client/

RUN npm run build --workspace=packages/client

# --- Runtime ---
FROM node:20-alpine
WORKDIR /app

COPY package.json package-lock.json ./
COPY packages/server/package.json ./packages/server/
COPY packages/client/package.json ./packages/client/

RUN npm ci

COPY src/ ./src/
COPY packages/server/ ./packages/server/

# Drop the built client next to the server so it can serve static files
COPY --from=builder /app/packages/client/dist ./packages/client/dist

EXPOSE 3001
ENV PORT=3001
ENV CLIENT_DIST=packages/client/dist

CMD ["node_modules/.bin/tsx", "packages/server/src/server/index.ts"]
