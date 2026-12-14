FROM nginx:1.24-alpine AS web
WORKDIR /usr/share/nginx/html

FROM node:26-alpine@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e
WORKDIR /app
COPY . .
CMD ["node", "index.js"]
