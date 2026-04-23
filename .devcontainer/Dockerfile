FROM node:18

WORKDIR /workspace

# Copy package files from project root
COPY package*.json ./

RUN npm install

# Copy full project
COPY . .

EXPOSE 3000

CMD ["node", "app.js"]