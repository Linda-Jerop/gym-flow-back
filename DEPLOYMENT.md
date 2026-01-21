# Deployment Guide: Render & Netlify

## Table of Contents
1. [Backend Deployment (Render)](#backend-deployment-render)
2. [Frontend Deployment (Netlify)](#frontend-deployment-netlify)
3. [Environment Variables](#environment-variables)
4. [Troubleshooting](#troubleshooting)

---

## Backend Deployment (Render)

### Prerequisites
- Render account ([render.com](https://render.com))
- GitHub repository with your code
- PostgreSQL database (Render will provision this)

### Step 1: Prepare Your Backend

1. **Verify requirements.txt** - Should include Gunicorn:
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

2. **Procfile already configured**:
```
web: gunicorn --workers 4 --bind 0.0.0.0:$PORT --timeout 120 run:app
```

3. **Dockerfile ready** for production deployment

### Step 2: Deploy to Render

1. Go to [render.com/dashboard](https://dashboard.render.com)
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub account and select `gym-flow-back` repository
4. Configure the web service:
   - **Name**: `gym-flow-api`
   - **Runtime**: `Python`
   - **Build Command**: `pip install -r requirements.txt && python init_db.py`
   - **Start Command**: `gunicorn --workers 4 --bind 0.0.0.0:$PORT --timeout 120 run:app`
   - **Plan**: Choose your plan (free tier available)

### Step 3: Add PostgreSQL Database

1. In Render Dashboard, click **"New +"** → **"PostgreSQL"**
2. Configure database:
   - **Name**: `gym-flow-db`
   - **Database**: `gym_flow_prod`
   - **User**: `postgres`
   - **Plan**: Free (or paid)
3. Render will provide `SQLALCHEMY_DATABASE_URI` automatically

### Step 4: Configure Environment Variables on Render

In Render Dashboard → Your Web Service → **Environment**:

| Variable | Value | Scope |
|----------|-------|-------|
| `FLASK_ENV` | `production` | All |
| `FLASK_APP` | `run.py` | All |
| `PYTHONUNBUFFERED` | `1` | All |
| `JWT_SECRET` | `<generate-secure-key>` | All |
| `SECRET_KEY` | `<generate-secure-key>` | All |
| `CORS_ORIGINS` | `https://your-frontend.netlify.app` | All |
| `SQLALCHEMY_DATABASE_URI` | Auto-linked from PostgreSQL | All |

**To generate secure keys**:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

### Step 5: Deploy

1. Push your code to GitHub:
```bash
git add .
git commit -m "Setup Render deployment configuration"
git push origin main
```

2. Render will automatically deploy when you push to GitHub

Your backend will be available at: `https://gym-flow-api.onrender.com` (or your chosen name)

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

### Render Backend Variables
```env
FLASK_ENV=production
FLASK_APP=run.py
PYTHONUNBUFFERED=1
SQLALCHEMY_DATABASE_URI=postgresql://user:pass@host/db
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

### Render Deployment Issues

**500 Internal Server Error**
- Check logs in Render Dashboard → Logs tab
- Verify `SQLALCHEMY_DATABASE_URI` is set correctly
- Ensure `init_db.py` ran successfully (check build logs)
- Check `CORS_ORIGINS` configuration

**Database Connection Failed**
- Verify PostgreSQL database is linked and running
- Check connection string format: `postgresql://user:pass@host:port/db`
- In Render, PostgreSQL is automatically created when adding a database
- View logs: Render Dashboard → PostgreSQL → Logs

**Application Won't Start**
- Check Python version compatibility (3.11+)
- Verify all dependencies in `requirements.txt`
- Check build logs for pip install errors
- Ensure `run.py` and `init_db.py` exist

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

## Moender
- View logs: Dashboard → Service → Logs tab
- Monitor metrics: Dashboard → Service → Metrics tab
- Auto-redeploy: Push to GitHub (if auto-deploy is enabled)
- Manual redeploy: Dashboard → Manual Deploy → Latest commit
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
