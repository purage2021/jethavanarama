FROM node:18-alpine

WORKDIR /app

# Copy package management files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application files
COPY . .

# Expose Next.js development port
EXPOSE 3000

# Run in development mode with live-reloading
CMD ["npm", "run", "dev"]
