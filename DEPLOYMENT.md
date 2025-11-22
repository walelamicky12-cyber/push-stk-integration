# Deploy M-Pesa Billing System to Render

This guide will help you deploy your M-Pesa billing system to Render.com and get a permanent public URL.

## Prerequisites

- GitHub account
- Render account (free tier available at https://render.com)

## Step 1: Push Code to GitHub

1. **Initialize Git repository** (if not already done):
   ```bash
   cd "c:\Users\windows 11 pro\.gemini\antigravity\scratch\mpesa_billing_site\utils\micky"
   git init
   git add .
   git commit -m "Initial commit - M-Pesa billing system"
   ```

2. **Create a new repository on GitHub**:
   - Go to https://github.com/new
   - Name it: `mpesa-billing-system`
   - Keep it public or private (your choice)
   - Don't initialize with README (we already have code)

3. **Push to GitHub**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/mpesa-billing-system.git
   git branch -M main
   git push -u origin main
   ```

## Step 2: Deploy on Render

1. **Sign up/Login to Render**:
   - Go to https://render.com
   - Sign up with GitHub (recommended)

2. **Create New Web Service**:
   - Click "New +" → "Web Service"
   - Connect your GitHub repository: `mpesa-billing-system`
   - Click "Connect"

3. **Configure the Web Service**:
   - **Name**: `micky-mpesa` (or your preferred name)
   - **Region**: Choose closest to Kenya (e.g., Frankfurt or Singapore)
   - **Branch**: `main`
   - **Root Directory**: Leave empty
   - **Runtime**: `Python 3`
   - **Build Command**: `./build.sh`
   - **Start Command**: `gunicorn billing_system.wsgi --log-file -`
   - **Instance Type**: `Free`

4. **Add Environment Variables**:
   Click "Advanced" → "Add Environment Variable" and add these:

   ```
   DJANGO_SECRET_KEY=django-insecure-ho_77p@p*)2nh)3#lve2vi!8$o04hd-+s3sq%@yg*&%s9md4k!
   DEBUG=False
   ALLOWED_HOSTS=micky-mpesa.onrender.com
   CSRF_TRUSTED_ORIGINS=https://micky-mpesa.onrender.com
   
   MPESA_CONSUMER_KEY=sI1BpoqQAEZuhDl8jrfWExDZVrmr1CImniD9mbJsjclm5ZqH
   MPESA_CONSUMER_SECRET=OPs2NXWsfRTZvAMVFN7G5xFKz8Drpm8vttI23mXEJrXPyca6xbXS3f6YBHfEVRuT
   MPESA_PASSKEY=bfb279f9aa9bdbcf158e97dd71a467cd2e0c893059b10f78e6b72ada1ed2c919
   MPESA_SHORTCODE=174379
   MPESA_ENV=sandbox
   ```

   **Note**: Replace `micky-mpesa` with your actual service name if different.

5. **Create the Service**:
   - Click "Create Web Service"
   - Render will automatically deploy your app
   - Wait 5-10 minutes for the first deployment

## Step 3: Access Your Live Site

Once deployment is complete, your site will be available at:
```
https://micky-mpesa.onrender.com
```

(Replace `micky-mpesa` with your actual service name)

## Step 4: Create Admin User

After deployment, you need to create an admin user to access the Django admin panel:

1. Go to your Render dashboard
2. Click on your web service
3. Click "Shell" tab
4. Run:
   ```bash
   python manage.py createsuperuser
   ```
5. Follow the prompts to create your admin account

## Troubleshooting

### Build Fails
- Check the build logs in Render dashboard
- Ensure all files are committed to GitHub
- Verify `build.sh` has correct permissions

### Static Files Not Loading
- Check that `STATIC_ROOT` is set correctly
- Verify WhiteNoise is in `MIDDLEWARE`
- Run `python manage.py collectstatic` locally to test

### Database Errors
- Render automatically provides a PostgreSQL database URL
- Check that `DATABASE_URL` environment variable is set
- Verify migrations ran successfully in build logs

### M-Pesa Not Working
- Verify all M-Pesa environment variables are set correctly
- Check that you're using sandbox credentials for testing
- Review application logs for API errors

## Important Notes

- **Free Tier Limitations**: Render's free tier spins down after 15 minutes of inactivity. First request after inactivity may take 30-60 seconds.
- **Database**: Render provides a free PostgreSQL database that expires after 90 days. You'll need to create a new one or upgrade.
- **HTTPS**: Render automatically provides SSL/HTTPS for your domain.
- **Custom Domain**: You can add a custom domain (like ymickyap.com) in Render's settings under "Custom Domains".

## Next Steps

1. Test your payment form at your Render URL
2. Make a test payment with M-Pesa sandbox
3. Access admin panel at `https://your-app.onrender.com/admin`
4. Monitor transactions in the admin panel
5. (Optional) Set up custom domain
