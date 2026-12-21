FROM --platform=$BUILDPLATFORM node:24-bookworm-slim AS build
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
COPY . .
RUN npm ci --no-audit --no-fund
RUN npm run build
RUN set -eu; dir=$(find dist -name index.html | head -1); test -n "$dir"; cp -r "$(dirname "$dir")" /site
RUN printf '%s\n' 'server { listen 8080; root /usr/share/nginx/html; location / { try_files $uri $uri/ /index.html; } }' > /tmp/atlas.conf
FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY --from=build /site /usr/share/nginx/html
COPY --from=build /tmp/atlas.conf /etc/nginx/conf.d/default.conf
USER 101
EXPOSE 8080
