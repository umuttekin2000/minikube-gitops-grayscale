FROM node:22-alpine AS builder
WORKDIR /build

COPY src/package*.json ./
RUN if [ -f package-lock.json ]; then npm ci; else npm install; fi

COPY src/scripts/ ./scripts/
COPY src/ ./src/
RUN npm run build

FROM nginx:1.27-alpine AS runtime
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /build/dist /usr/share/nginx/html

EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
