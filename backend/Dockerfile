FROM node:20-alpine

# Patch OS packages
RUN apk upgrade --no-cache

WORKDIR /app
COPY package*.json /app/
#RUN npm ci --omit=dev
RUN npm ci --omit=dev --foreground-scripts --verbose
COPY . /app/

# npm is only needed to install; remove it from the runtime image
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

EXPOSE 5001
USER node
CMD ["node","app.js"]