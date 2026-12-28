FROM nginx:1.24-alpine AS web
WORKDIR /usr/share/nginx/html

FROM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33
WORKDIR /app
COPY . .
CMD ["node", "index.js"]
