# Use Node.js base image
FROM mhart/alpine-node

# Enable corepack to use pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

# Set working directory
WORKDIR /app

# Copy package.json and install dependencies
COPY package*.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

# Copy the rest of the app
COPY . .

# Expose the server port (change accordingly)
EXPOSE 5000

# Run the server
CMD ["node", "payments.js"]