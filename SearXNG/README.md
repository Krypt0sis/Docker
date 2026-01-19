# SearXNG Docker Setup for macOS

This Docker setup allows you to run SearXNG in a container without installing it directly on your Mac.

## Prerequisites

- Docker Desktop for Mac installed and running
- Terminal access

## Quick Start

### Option 1: Using Docker Compose (Recommended)

1. Build and start the container:
   ```bash
   docker-compose up -d
   ```

2. Access SearXNG in your browser:
   ```
   http://localhost:8888
   ```

3. Stop the container:
   ```bash
   docker-compose down
   ```

### Option 2: Using Docker Commands Directly

1. Build the image:
   ```bash
   docker build -t searxng:latest .
   ```

2. Run the container:
   ```bash
   docker run -d -p 8888:8888 --name searxng searxng:latest
   ```

3. Access SearXNG in your browser:
   ```
   http://localhost:8888
   ```

4. Stop the container:
   ```bash
   docker stop searxng
   ```

5. Remove the container:
   ```bash
   docker rm searxng
   ```

## Updating SearXNG

To update to the latest version:

```bash
# Stop and remove the old container
docker-compose down

# Rebuild with no cache to get latest code
docker-compose build --no-cache

# Start the updated container
docker-compose up -d
```

## Customizing Settings

If you want to customize SearXNG settings:

1. Copy the default settings from the container:
   ```bash
   docker cp searxng:/etc/searxng/settings.yml ./settings.yml
   ```

2. Edit `settings.yml` with your preferred settings

3. Uncomment the volume mount in `docker-compose.yml`:
   ```yaml
   volumes:
     - ./settings.yml:/etc/searxng/settings.yml:ro
   ```

4. Restart the container:
   ```bash
   docker-compose restart
   ```

## Viewing Logs

To see what's happening in the container:

```bash
docker-compose logs -f
```

Or with direct Docker:

```bash
docker logs -f searxng
```

## Troubleshooting

### Container won't start
- Check if port 8888 is already in use: `lsof -i :8888`
- View container logs: `docker-compose logs`

### Can't access http://localhost:8888
- Verify container is running: `docker ps`
- Check Docker Desktop is running
- Try restarting Docker Desktop

### Apple Silicon (M1/M2/M3) Notes
This image should work on both Intel and Apple Silicon Macs. The base image will automatically use the correct architecture.

## Clean Up

To completely remove everything:

```bash
# Stop and remove container
docker-compose down

# Remove the image
docker rmi searxng:latest

# Remove unused Docker resources
docker system prune -a
```
