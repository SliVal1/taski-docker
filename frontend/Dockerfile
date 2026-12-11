FROM node:18-alpine
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json
RUN npm ci && npm install http-server
COPY . .
RUN npm run build
CMD ["npx", "http-server", "-p", "8000", "-a", "0.0.0.0", "/app/build"]
