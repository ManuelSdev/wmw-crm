# 1. Imagen efímera para extraer Node.js oficial
FROM node:22-bookworm-slim AS node-source

# 2. Contenedor de desarrollo oficial de Microsoft (Debian Bookworm)
FROM mcr.microsoft.com/devcontainers/python:3.12-bookworm
ENV DEBIAN_FRONTEND=noninteractive

# Instalar ripgrep en el sistema base (obligatorio para Roo Code)
RUN apt-get update && apt-get install -y ripgrep && rm -rf /var/lib/apt/lists/*

# Extraer Node.js y npm directamente de la imagen oficial
COPY --from=node-source /usr/local/bin/node /usr/local/bin/node
COPY --from=node-source /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx