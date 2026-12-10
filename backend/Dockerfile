FROM node:24-alpine AS build
RUN apk upgrade --no-cache
WORKDIR /app
COPY package.json ./
RUN npm install --no-audit --no-fund
COPY tsconfig.json ./
COPY src ./src
COPY test ./test
RUN npm run build && npm prune --omit=dev
FROM node:24-alpine
# Only the Node runtime and application dependencies are needed in this stage.
RUN apk upgrade --no-cache && rm -rf /usr/local/lib/node_modules /opt/yarn* /root/.npm \
    /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack /usr/local/bin/yarn /usr/local/bin/yarnpkg
WORKDIR /app
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/src/migrations ./src/migrations
COPY package.json ./
RUN chmod -R a+rX /app
USER node
EXPOSE 8080
CMD ["node","dist/src/server.js"]
