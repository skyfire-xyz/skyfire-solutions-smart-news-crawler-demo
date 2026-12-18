FROM node:24-alpine AS builder

WORKDIR /app

COPY package*.json yarn.lock ./
RUN yarn install --frozen-lockfile

COPY tsconfig.json ./
COPY src ./src
COPY .env* ./

RUN yarn build

FROM dopplerhq/cli:3.76.5 AS doppler

FROM node:24-alpine

WORKDIR /app

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Doppler CLI, so Render can start the service with `doppler run -- ...`.
# The default CMD below does not use it.
COPY --from=doppler /bin/doppler /usr/local/bin/doppler

COPY package*.json yarn.lock ./
RUN yarn install --frozen-lockfile && yarn cache clean

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/.env* ./
COPY src ./src
COPY tsconfig.json ./

USER nodejs

EXPOSE 4000

CMD ["yarn", "dev"]