FROM node:22-alpine

ENV NODE_ENV=production
ENV PHOTOS_DIR=/var/www/photos.example.com

WORKDIR /app

COPY package.json package-lock.json* ./

RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

COPY . .

EXPOSE 3000

RUN mkdir -p $PHOTOS_DIR && \
    chown -R node:node $PHOTOS_DIR

USER node

CMD ["npm", "start"]