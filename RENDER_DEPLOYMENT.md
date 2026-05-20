# Render Deployment Guide for PlotWeaver Web

## Project Status
✅ **Application is fully functional and ready for deployment**
- Django server runs without errors
- Database migrations applied successfully
- All templates available
- Static files configured

## Environment Variables for Render

Add these environment variables in your Render dashboard (Settings → Environment):

```
# Security
DJANGO_SECRET_KEY=<generate-a-random-secret-key-here>
DJANGO_DEBUG=False

# Hosting
DJANGO_ALLOWED_HOSTS=your-app-name.onrender.com,localhost

# SSL/Security (enable for production)
DJANGO_SECURE_SSL_REDIRECT=True
DJANGO_SESSION_COOKIE_SECURE=True
DJANGO_CSRF_COOKIE_SECURE=True
DJANGO_SECURE_HSTS_SECONDS=31536000
DJANGO_SECURE_HSTS_INCLUDE_SUBDOMAINS=True
DJANGO_SECURE_HSTS_PRELOAD=False

# Static Files
DJANGO_STATIC_URL=/static/
DJANGO_STATIC_ROOT=staticfiles

# Database (if using PostgreSQL on Render)
DATABASE_URL=<automatically-set-by-render-if-using-postgres>
```

## How to Generate DJANGO_SECRET_KEY

Run this command to generate a secure secret key:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Or use this online generator: https://djecrety.ir/

## Render Dashboard Configuration

1. **Create a new Web Service**
   - Connect your GitHub repository
   - Select branch to deploy (usually `main` or `master`)

2. **Set Build Command**
   ```
   pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --noinput
   ```

3. **Set Start Command**
   ```
   gunicorn plotweaverweb.wsgi:application --log-file -
   ```

4. **Add Environment Variables** (from the list above)

5. **Optional: Set up PostgreSQL Database**
   - Create a PostgreSQL database in Render
   - Render will automatically set `DATABASE_URL`
   - The app will use it automatically via `dj-database-url`

## Files for Deployment

✅ **render.yaml** - Service configuration (already created)
✅ **Procfile** - Process file for Render (already created)
✅ **runtime.txt** - Python version specification (already created)
✅ **requirements.txt** - Dependencies (already updated)
✅ **.env.example** - Environment variables template (already created)

## Deployment Steps

1. Push code to GitHub:
   ```bash
   git add .
   git commit -m "Prepare for Render deployment"
   git push
   ```

2. Go to Render Dashboard (https://dashboard.render.com)

3. Click "New +" → "Web Service"

4. Connect your GitHub repository

5. Fill in the configuration:
   - **Name**: plotweaver-web (or your preferred name)
   - **Build Command**: `pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --noinput`
   - **Start Command**: `gunicorn plotweaverweb.wsgi:application --log-file -`

6. Add all environment variables (listed above)

7. Click "Create Web Service"

8. Wait for deployment to complete (5-10 minutes)

## Troubleshooting

### Application Error
- Check the Logs in Render dashboard
- Ensure all environment variables are set
- Verify `DJANGO_SECRET_KEY` is properly set

### Static Files Not Loading
- Confirm `collectstatic` ran during build (check logs)
- Ensure `DJANGO_STATIC_ROOT=staticfiles` is set

### Database Connection Issues
- If using PostgreSQL, verify `DATABASE_URL` is automatically set
- Run migrations: `python manage.py migrate`

### 502 Bad Gateway
- Check Render logs for errors
- Verify the start command is correct
- Ensure all dependencies in requirements.txt are installed

## Monitoring

Access your deployed app at: `https://your-app-name.onrender.com`

View logs in Render dashboard:
- Settings → Logs
- Watch real-time logs during requests

## Local Testing (Before Deploying)

Test the production settings locally:

```bash
export DJANGO_DEBUG=False
export DJANGO_ALLOWED_HOSTS='*'
export DJANGO_SECURE_SSL_REDIRECT=False
export DJANGO_SESSION_COOKIE_SECURE=False
export DJANGO_CSRF_COOKIE_SECURE=False

python manage.py check --deploy
python manage.py runserver
```

## Additional Notes

- Email functionality: Configure email backend in settings if needed
- Media files: Store in Render Disk or third-party service (AWS S3, etc.)
- Database backups: Enable in Render dashboard for PostgreSQL
- SSL certificates: Automatically provided by Render
