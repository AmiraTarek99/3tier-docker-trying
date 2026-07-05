# Stage 1: Install dependencies
# node:18-alpine is 180MB vs node:18 which is 1.1GB
FROM node:18-alpine AS builder

WORKDIR /app

# Limit Node.js heap to 256MB during install
ENV NODE_OPTIONS="--max-old-space-size=256"

COPY package.json package-lock.json ./

# --omit=dev replaces the deprecated --only=production flag
RUN npm ci --omit=dev --prefer-offline

COPY . .

# Stage 2: Run app in slim Alpine image
FROM node:18-alpine

# Create non-root user (Alpine syntax)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# Copy only what we need from the builder stage
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app .

RUN chown -R appuser:appgroup /app
USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --start-period=20s --retries=5 \
  CMD wget -qO- http://localhost:5000/health 2>/dev/null || \
      wget -qO- http://localhost:5000 2>/dev/null || exit 1

CMD ["node", "server.js"]