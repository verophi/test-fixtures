FROM nginx:1.24-alpine AS web
WORKDIR /usr/share/nginx/html

FROM node:26-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb
WORKDIR /app
COPY . .
CMD ["node", "index.js"]
