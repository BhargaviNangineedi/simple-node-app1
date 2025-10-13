# Step 1: use Node.js image as base
FROM node:18-alpine

# Step 2: create a working folder inside container
WORKDIR /app

# Step 3: copy package.json (if you have one) and install dependencies
COPY package*.json ./
RUN npm install

# Step 4: copy your code
COPY . .

# Step 5: tell how to start your app
CMD ["node", "app.js"]
