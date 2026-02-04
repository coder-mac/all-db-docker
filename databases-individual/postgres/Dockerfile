# Use the official PostgreSQL image
FROM postgres:16.3-alpine

# Update and install security patches
RUN apk update && apk upgrade --no-cache && rm -rf /var/cache/apk/*

# Set environment variables for PostgreSQL
ENV POSTGRES_USER=postgres
ENV POSTGRES_PASSWORD=postgres
ENV POSTGRES_DB=mydb

# Expose the default PostgreSQL port
EXPOSE 5432