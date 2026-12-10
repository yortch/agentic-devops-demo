# Multi-stage build for React frontend
FROM node:20-alpine AS build
WORKDIR /app

# Optional npm registry override (e.g. a corporate feed proxy); empty uses the public registry
ARG NPM_REGISTRY=""

# Copy package files and install dependencies (cached layer)
COPY package*.json ./
RUN if [ -n "$NPM_REGISTRY" ]; then npm config set registry "$NPM_REGISTRY"; fi && npm ci

# Copy source code and build
COPY . ./
RUN npm run build

# Production stage with Nginx
FROM nginx:1.30.7-alpine@sha256:caf4e1e032a20f9c3c5e28fc7f25ffd768ad8677b4975c54193075997b3a97e3
WORKDIR /usr/share/nginx/html

# Remove default nginx static files
RUN rm -rf ./*

# Copy built files from build stage
COPY --from=build /app/dist .

# Copy custom nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy entrypoint script for runtime config
COPY docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh

# Expose port
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost/ || exit 1

# Use entrypoint to generate runtime config
ENTRYPOINT ["/docker-entrypoint.sh"]
