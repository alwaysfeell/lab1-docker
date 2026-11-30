FROM node:18-bookworm-slim
RUN apt-get update \
    && apt-get install -y --no-install-recommends netcat-openbsd \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /usr/src/app
COPY package.json ./
RUN npm install
COPY . .
RUN sed -i 's/\r$//' wait-for && chmod +x wait-for
EXPOSE 8080
CMD ["./wait-for", "database:27017", "-t", "60", "--", "node", "server.js"]
