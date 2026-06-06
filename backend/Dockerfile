FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package.json and package-lock.json (if available)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose port 5000
EXPOSE 5000

# Start the Express backend
# If you use nodemon, you might want to use CMD ["npm", "run", "dev"] instead
CMD ["npm", "start"]
