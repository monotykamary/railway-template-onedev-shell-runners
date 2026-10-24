FROM docker.io/library/node:22.23.4-alpine@sha256:fe4f6d74e20370acb04ad889077d14d0f64a9c8ea6a42bc60cddf1e844699914
WORKDIR /app
COPY package.json planner.js index.js ./
ENV PORT=3000
EXPOSE 3000
CMD ["node", "index.js"]
