# Stage 1: Build React App
# Stage 1: Build React App
# node:18-alpine is 180MB vs node:18 which is 1.1GB
# On a 1GB VM, node:18 alone would freeze the build
FROM node:18-alpine AS builder

WORKDIR /app

# Limit Node.js heap to 256MB during build
# Without this npm install can spike to 500MB+ and kill the VM
ENV NODE_OPTIONS="--max-old-space-size=256"

# Copy package files first so Docker caches this layer
# npm install only re-runs if package.json changes
COPY package.json package-lock.json ./
RUN npm ci --prefer-offline

COPY . .
RUN npm run build

# Stage 2: Serve with Nginx
# The node:18-alpine from stage 1 is thrown away here
# Only the compiled /app/build files are copied into the final image
FROM nginx:alpine

COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=builder /app/build /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD nc -z localhost 80 || exit 1

CMD ["nginx", "-g", "daemon off;"]