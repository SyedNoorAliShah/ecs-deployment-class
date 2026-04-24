FROM node:20-alpine

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --prefer-offline --timeout=300000 --retry=5

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]