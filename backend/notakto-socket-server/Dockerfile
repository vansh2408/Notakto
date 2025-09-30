# Use an official Node.js image
FROM mhart/alpine-node

# Enable corepack to use pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

# Set working directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json pnpm-lock.yaml ./

# Install dependencies
RUN pnpm install --frozen-lockfile

# Copy the rest of the application
COPY . .

# Expose WebSocket server port
EXPOSE 8000

# Start the WebSocket server
CMD ["node", "livematch.js"]
