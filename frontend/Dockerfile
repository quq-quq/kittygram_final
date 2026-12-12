FROM node:18 AS build
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci

COPY . .
RUN npm run build
RUN npm install --global http-server@14.1.1

FROM node:18
WORKDIR /app
COPY --from=build /app/build /app/build
COPY --from=build /usr/local/lib/node_modules/http-server /usr/local/lib/node_modules/http-server

CMD ["node", "/usr/local/lib/node_modules/http-server/bin/http-server", "-p", "8000", "/app/build"]
