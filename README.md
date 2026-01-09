# Airbnb Clone - Authentication & Authorization

A full-stack Airbnb clone built with Express.js, MongoDB, and EJS templating, featuring user authentication and authorization.

## Features

- User Authentication (Login/Signup)
- Session Management with MongoDB
- Host and Guest functionality
- Home listings management
- Favorites and Bookings
- Responsive design with Tailwind CSS

## Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account (or local MongoDB)
- npm or yarn

## Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd "Chapter 19 - Authentication and Authorization"
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   
   Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
   
   Update `.env` with your values:
   ```
   PORT=3003
   MONGODB_URI=your_mongodb_connection_string
   SESSION_SECRET=your_secret_key_here
   NODE_ENV=development
   ```

4. **Build Tailwind CSS**
   ```bash
   npm run build:css
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Access the application**
   
   Open your browser and navigate to `http://localhost:3003`

## Production Deployment

### Deploy to Render (Recommended)

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Prepare for deployment"
   git push origin main
   ```

2. **Create a Render account**
   - Go to [render.com](https://render.com)
   - Sign up with GitHub

3. **Create a New Web Service**
   - Click "New" → "Web Service"
   - Connect your GitHub repository
   - Configure:
     - **Name:** your-app-name
     - **Environment:** Node
     - **Build Command:** `npm install && npm run build:css`
     - **Start Command:** `npm start`
     - **Instance Type:** Free

4. **Add Environment Variables**
   
   In Render dashboard, add:
   ```
   MONGODB_URI=your_mongodb_atlas_uri
   SESSION_SECRET=your_strong_secret_key
   NODE_ENV=production
   ```
   
   **Note:** PORT is automatically set by Render

5. **Deploy**
   - Click "Create Web Service"
   - Render will automatically build and deploy your app

### Deploy to Railway

1. **Install Railway CLI**
   ```bash
   npm i -g @railway/cli
   ```

2. **Login and Initialize**
   ```bash
   railway login
   railway init
   ```

3. **Add Environment Variables**
   ```bash
   railway variables set MONGODB_URI=your_mongodb_uri
   railway variables set SESSION_SECRET=your_secret
   railway variables set NODE_ENV=production
   ```

4. **Deploy**
   ```bash
   railway up
   ```

### Deploy to Heroku

1. **Install Heroku CLI**
   ```bash
   npm install -g heroku
   ```

2. **Login and Create App**
   ```bash
   heroku login
   heroku create your-app-name
   ```

3. **Set Environment Variables**
   ```bash
   heroku config:set MONGODB_URI=your_mongodb_uri
   heroku config:set SESSION_SECRET=your_secret
   heroku config:set NODE_ENV=production
   ```

4. **Deploy**
   ```bash
   git push heroku main
   ```

## NPM Scripts

- `npm start` - Start production server
- `npm run dev` - Start development server with hot reload
- `npm run tailwind` - Watch and compile Tailwind CSS
- `npm run build:css` - Build Tailwind CSS for production

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `PORT` | Server port (auto-set by most platforms) | No (default: 3003) |
| `MONGODB_URI` | MongoDB connection string | Yes |
| `SESSION_SECRET` | Secret for session encryption | Yes |
| `NODE_ENV` | Environment (development/production) | No |

## Project Structure

```
├── controllers/       # Route controllers
├── models/           # Database models
├── routes/           # Express routes
├── views/            # EJS templates
├── public/           # Static assets (CSS, images)
├── utils/            # Utility functions
├── app.js            # Application entry point
└── package.json      # Dependencies and scripts
```

## Important Notes

- Never commit `.env` file to version control
- Ensure MongoDB Atlas allows connections from all IPs (0.0.0.0/0) for cloud deployments
- Build Tailwind CSS before deploying (`npm run build:css`)
- Use strong SESSION_SECRET in production

## Troubleshooting

**Issue: Database connection fails**
- Verify MongoDB URI is correct
- Check if MongoDB Atlas IP whitelist includes deployment platform IPs

**Issue: Sessions not persisting**
- Ensure SESSION_SECRET is set
- Verify connect-mongodb-session is properly configured

**Issue: CSS not loading**
- Run `npm run build:css` before deployment
- Ensure `public/output.css` exists

## License

ISC

## Author

Your Name
