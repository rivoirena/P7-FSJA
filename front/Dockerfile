# ---- Build ----
FROM node:26.15.1-alpine3.25 AS build
WORKDIR /src

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build -- --configuration production

# ---- Runtime ----
FROM caddy:2.11.9-alpine
COPY --from=build /src/dist/microcrm/browser /app/front
COPY Caddyfile /etc/caddy/Caddyfile

EXPOSE 80 443
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD wget -q --spider --no-check-certificate https://localhost/ || exit 1