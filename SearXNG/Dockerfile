FROM python:3.11-slim

# Set environment variables
ENV SEARXNG_SETTINGS_PATH=/etc/searxng/settings.yml
ENV SEARXNG_BIND_ADDRESS=0.0.0.0
ENV SEARXNG_PORT=8888
ENV PYTHONUNBUFFERED=1

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    build-essential \
    libxslt-dev \
    zlib1g-dev \
    libffi-dev \
    libssl-dev \
    openssl \
    && rm -rf /var/lib/apt/lists/*

# Create working directory
WORKDIR /app

# Clone SearXNG repository
RUN git clone https://github.com/searxng/searxng.git .

# Upgrade pip and install basic dependencies
RUN pip install --no-cache-dir -U pip setuptools wheel pyyaml

# CRITICAL: Create settings directory and file BEFORE installing SearXNG
# This is required because SearXNG's __init__.py imports settings during setup
RUN mkdir -p /etc/searxng && \
    sed "s|ultrasecretkey|$(openssl rand -hex 32)|g" searx/settings.yml > /etc/searxng/settings.yml

# Now install all requirements
RUN pip install --no-cache-dir -r requirements.txt

# Finally install SearXNG itself (now settings.yml exists)
RUN pip install --no-cache-dir --no-build-isolation -e .

# Expose port
EXPOSE 8888

# Run SearXNG
CMD ["python", "searx/webapp.py"]