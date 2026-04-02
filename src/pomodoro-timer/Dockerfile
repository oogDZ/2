# src/pomodoro-timer/Dockerfile
# Стандарт: platform/.instructions/standard-docker.md
# Multi-stage: builder → runtime

# === Builder ===
FROM node:20-slim AS builder
WORKDIR /app

# Зависимости копируются первыми — layer cache не инвалидируется при изменении кода
COPY package.json package-lock.json* ./
RUN npm ci --ignore-scripts

COPY . .
RUN npm run build

# === Runtime ===
FROM node:20-slim AS runtime
WORKDIR /app

# Non-root user
RUN addgroup --system app && adduser --system --ingroup app app

# Копируем только собранный артефакт и минимальные зависимости для dev-сервера
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/vite.config.ts ./vite.config.ts
COPY --from=builder /app/index.html ./index.html

USER app

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173"]
