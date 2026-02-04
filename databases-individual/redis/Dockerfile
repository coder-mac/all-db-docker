# Use the official Redis image as base
FROM redis:alpine

# Update Alpine packages to reduce vulnerabilities
RUN apk update && apk upgrade --no-cache

# Copy custom Redis config file into the container
COPY redis.conf /usr/local/etc/redis/redis.conf

# Run Redis with the custom config
CMD ["redis-server", "/usr/local/etc/redis/redis.conf"]
