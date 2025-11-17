# ---------- Build stage ----------
FROM node:18-alpine AS build
WORKDIR /app

# Copy package files and install
COPY package*.json ./
RUN npm install --legacy-peer-deps

# Copy source and build
COPY . .
RUN npm run build

# ---------- Run stage (nginx) ----------
FROM nginx:alpine AS runtime
# Prepare target
WORKDIR /usr/share/nginx/html
RUN rm -rf ./*

# Copy entire app folder from build stage (guarantees /app exists)
COPY --from=build /app /tmp/app

# Move whichever build output exists into nginx html
# Try common locations: /tmp/app/dist, /tmp/app/dist/<name>, /tmp/app/build, /tmp/app/out
RUN set -eux; \
    if [ -d /tmp/app/dist ] && [ "$(ls -A /tmp/app/dist)" ]; then \
        cp -a /tmp/app/dist/. .; \
    elif find /tmp/app/dist -mindepth 2 -maxdepth 2 -type d | read; then \
        # handle angular dist/<project-name> pattern (copy its contents)
        cp -a /tmp/app/dist/*/. . 2>/dev/null || true; \
    elif [ -d /tmp/app/build ] && [ "$(ls -A /tmp/app/build)" ]; then \
        cp -a /tmp/app/build/. .; \
    elif [ -d /tmp/app/out ] && [ "$(ls -A /tmp/app/out)" ]; then \
        cp -a /tmp/app/out/. .; \
    else \
        echo "Warning: No build output found in /tmp/app (checked dist, build, out)."; \
    fi

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
