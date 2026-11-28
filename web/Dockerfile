# syntax=docker/dockerfile:1
# Patrol web-кабинет: multi-stage (node build → nginx static+proxy)

FROM node:22-alpine AS build
WORKDIR /build
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# VITE_API_URL пуст → same-origin /api/v1 (проксирует nginx)
RUN npm run build

FROM nginx:1.27-alpine AS runtime
COPY --from=build /build/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
