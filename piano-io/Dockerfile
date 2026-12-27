FROM node:24.22.2-alpine@sha256:a34ab6d7f6f4813f4d0c5469d74685604b962fbdbf5793a7bc7b4998ecb867c8
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
EXPOSE 3002
USER node
CMD ["node","src/index.js"]
