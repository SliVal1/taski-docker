FROM node:18-alpine
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN for i in 1 2 3 4 5 6 7 8; do \
      npm install --registry=https://npm-mirror.gitverse.ru \
        --maxsockets=1 \
        --fetch-retries=10 \
        --fetch-retry-mintimeout=20000 \
        --fetch-retry-maxtimeout=180000 \
        --fetch-timeout=600000 \
      && break; \
      echo "Повтор npm install $i"; sleep 5; \
    done

RUN npm install --registry=https://npm-mirror.gitverse.ru \
      --maxsockets=1 --fetch-retries=10 --fetch-retry-mintimeout=20000 \
      --fetch-retry-maxtimeout=180000 --fetch-timeout=600000 http-server

COPY . .
RUN npm run build

# Эта команда запустит встроенный сервер на Node.js, который будет раздавать
# содержимое директории /app/build на порте 8000
CMD ["npx", "http-server", "-p", "8000", "-a", "0.0.0.0", "/app/build"]
