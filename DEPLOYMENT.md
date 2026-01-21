# Deployment Guide: Railway & Netlify

## Table of Contents
1. [Backend Deployment (Railway)](#backend-deployment-railway)
2. [Frontend Deployment (Netlify)](#frontend-deployment-netlify)
3. [Environment Variables](#environment-variables)
4. [Troubleshooting](#troubleshooting)

---

## Backend Deployment (Railway)

### Prerequisites
- Railway account ([railway.app](https://railway.app))
- GitHub repository with your code
- PostgreSQL database instance

### Step 1: Prepare Your Backend

1. **Update requirements.txt** - Add Gunicorn for production:
```bash
pip install gunicorn
pip freeze > requirements.txt
```

Current requirements should include:
```
flask
flask-cors
flask_sqlalchemy
flask-jwt-extended
flasgger
pytest
bcrypt
python-dotenv
psycopg2-binary
gunicorn
```

2. **Create Procfile** (already created):
```
web: gunicorn --workers 4 --bind 0.0.0.0:$PORT --timeout 120 run:app
```

3. **Update Dockerfile** - Already configured for Railway

### Step 2: Deploy to Railway

#### Option A: Using Railway CLI
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login to Railway
railway login

# Initialize project in your project directory
railway init

# Link to GitHub repo (if prompted)
railway link

# Deploy
railway up
```

#### Option B: Using Railway Dashboard
1. Go to [railway.app](https://railway.app/dashboard)
2. Click **"New Project"** → **"Deploy from GitHub repo"**
3. Select your repository (`gym-flow-back`)
4. Railway will automatically detect `Dockerfile`
5. Configure environment variables (see below)
6. Click **"Deploy"**

### Step 3: Configure Environment Variables on Railway

In Railway Dashboard:
1. Go to your project
2. Click on the **"api"** service
3. Go to **"Variables"** tab
4. Add the following variables:

| Variable | Value | Notes |
|----------|-------|-------|
| `FLASK_ENV` | `production` | |
| `FLASK_APP` | `run.py` | |
| `PORT` | `5000` | Railway will inject this automatically |
| `DATABASE_URL` | `postgresql://user:pass@host:port/dbname` | From Railway PostgreSQL plugin |
| `JWT_SECRET` | `your-secure-secret-key` | Generate a strong key |
| `SECRET_KEY` | `your-secret-key` | For Flask session management |
| `CORS_ORIGINS` | `https://your-frontend.netlify.app` | Your Netlify domain |

### Step 4: Add PostgreSQL Database

1. In Railway Dashboard, click **"+ New"**
2. Select **"Database"** → **"PostgreSQL"**
3. Railway will automatically link the `DATABASE_URL` variable
4. Initialize your database by triggering a deploy:
   ```bash
   railway run python init_db.py
   ```

### Step 5: Deploy
```bash
# Push to GitHub to trigger auto-deploy
git push origin main

# Or manually deploy via CLI
railway up
```

Your backend will be available at: `https://your-project-name.up.railway.app`

---

## Frontend Deployment (Netlify)

### Prerequisites
- Netlify account ([netlify.com](https://netlify.com))
- Frontend repository (gym-flow-front)
- Frontend built successfully

### Step 1: Prepare Your Frontend

1. **Update API endpoints** in your frontend to use Railway URL:
```javascript
// Before
const API_URL = 'http://localhost:5000'

// After
const API_URL = process.env.REACT_APP_API_URL || 'https://your-railway-app.up.railway.app'
```

2. **Create `.env` files**:
```bash
# .env.development
REACT_APP_API_URL=http://localhost:5000

# .env.production
REACT_APP_API_URL=https://your-railway-app.up.railway.app
```

3. **Update CORS in backend** (`app/config/settings.py`):
```python
CORS_ORIGINS = os.getenv(
    'CORS_ORIGINS',
    'http://localhost:3000,https://your-frontend.netlify.app'
).split(',')
```

### Step 2: Deploy to Netlify

#### Option A: Connect GitHub
1. Go to [netlify.com](https://netlify.com/app)
2. Click **"Add new site"** → **"Import an existing project"**
3. Connect your GitHub account
4. Select your `gym-flow-front` repository
5. Configure build settings:
   - **Build command**: `npm run build` (or `yarn build`)
   - **Publish directory**: `build` (or `dist` for Vite)
6. Add environment variables (Production only):
   - `REACT_APP_API_URL`: `https://your-railway-app.up.railway.app`
7. Click **"Deploy site"**

#### Option B: Manual Deployment
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

### Step 3: Configure Domain (Optional)
1. In Netlify, go to **"Domain settings"**
2. Add custom domain or use the provided `*.netlify.app` URL
3. SSL certificate is automatic

Your frontend will be available at: `https://your-site-name.netlify.app`

---

## Environment Variables Summary

### Railway Backend Variables
```env
FLASK_ENV=production
FLASK_APP=run.py
PORT=5000
DATABASE_URL=postgresql://user:pass@host/db
JWT_SECRET=<generate-secure-key>
SECRET_KEY=<generate-secure-key>
CORS_ORIGINS=https://your-frontend.netlify.app
```

### Netlify Frontend Variables
```env
REACT_APP_API_URL=https://your-railway-app.up.railway.app
```

---

## Troubleshooting

### Railway Deployment Issues

**500 Internal Server Error**
- Check logs: `railway logs`
- Verify `DATABASE_URL` is set correctly
- Ensure `init_db.py` ran successfully
- Check CORS_ORIGINS configuration

**Database Connection Failed**
- Verify PostgreSQL plugin is connected
- Run: `railway run python init_db.py`
- Check `DB_HOST`, `DB_PORT`, `DB_NAME` match

**Application Won't Start**
- Check Python version compatibility
- Verify all dependencies in `requirements.txt`
- Ensure `run.py` exists and is executable

### Netlify Deployment Issues

**CORS Errors**
- Verify `CORS_ORIGINS` includes your Netlify domain
- Clear browser cache and retry
- Check backend is responding on correct URL

**Blank Page**
- Check browser console for errors
- Verify `REACT_APP_API_URL` is set correctly
- Check network tab for API calls

**Build Failures**
- Check build logs in Netlify dashboard
- Verify `npm run build` works locally
- Ensure all environment variables are set

---

## Monitoring & Updates

### Railway
- View logs: Dashboard → Service → Logs
- Monitor metrics: Dashboard → Service → Metrics
- Redeploy: Push to GitHub or use `railway up`

### Netlify
- View logs: Site → Deploys → Deploy logs
- Monitor performance: Site → Analytics
- Auto-deploy on push to `main` branch

---

## Security Best Practices

1. **Never commit `.env` files** with secrets
2. **Generate strong JWT secrets**: `python -c "import secrets; print(secrets.token_urlsafe(32))"`
3. **Use HTTPS only** (automatic with Railway & Netlify)
4. **Rotate secrets regularly**
5. **Enable two-factor authentication** on Railway & Netlify
6. **Use environment-specific variables** (dev, staging, prod)
