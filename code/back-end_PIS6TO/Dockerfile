FROM node:22-bookworm-slim AS dependencies

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:22-bookworm-slim AS runtime

WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3000

RUN apt-get update \
  && apt-get upgrade -y --no-install-recommends \
  && rm -rf /var/lib/apt/lists/*

COPY --from=dependencies --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node app.js ./app.js
COPY --chown=node:node bin ./bin
COPY --chown=node:node public ./public
COPY --chown=node:node src ./src
COPY --chown=node:node views ./views

USER node
EXPOSE 3000

CMD ["node", "./bin/www"]
