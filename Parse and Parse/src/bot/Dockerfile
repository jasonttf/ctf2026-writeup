FROM node:25 as deps
WORKDIR /app
COPY ./package.json .
RUN npm install

FROM node:25

RUN apt-get update -y
RUN npx playwright install-deps

RUN adduser bot

USER bot
RUN npx playwright install chromium

EXPOSE 80

COPY --from=deps /app/node_modules /home/bot/node_modules
COPY . /home/bot/
USER bot
CMD ["node", "/home/bot/index.js"]
