# 🚀 Deployment Guide

This guide will walk you through deploying your Burmese Notion Widgets to GitHub and Vercel.

## Step 1: Push to GitHub

### Create a new repository on GitHub

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** button in the top right corner
3. Select **New repository**
4. Name it: `burmese-notion-widgets`
5. Choose **Public** (required for free Notion embedding)
6. Do NOT initialize with README (we already have one)
7. Click **Create repository**

### Push your code to GitHub

In your terminal, run these commands from the project folder:

```bash
# Add the remote repository
git remote add origin https://github.com/YOUR-USERNAME/burmese-notion-widgets.git

# Push to GitHub
git push -u origin master
```

Replace `YOUR-USERNAME` with your actual GitHub username.

## Step 2: Deploy to Vercel

### Option A: Deploy via Vercel Dashboard (Recommended)

1. Go to [Vercel](https://vercel.com) and sign in (you can use your GitHub account)
2. Click **Add New** → **Project**
3. Import your `burmese-notion-widgets` repository from GitHub
4. Vercel will automatically detect the configuration
5. Click **Deploy**
6. Wait for deployment to complete (usually 1-2 minutes)
7. Your site will be live at: `https://your-project.vercel.app`

### Option B: Deploy via Vercel CLI

```bash
# Install Vercel CLI (if not already installed)
npm i -g vercel

# Login to Vercel
vercel login

# Deploy the project
vercel

# Follow the prompts and accept the defaults
```

## Step 3: Get Your Widget URLs

After deployment, your widgets will be available at:

```
https://your-project.vercel.app/
https://your-project.vercel.app/widgets/digital-clock.html
https://your-project.vercel.app/widgets/analog-clock.html
https://your-project.vercel.app/widgets/quotes.html
https://your-project.vercel.app/widgets/calendar.html
https://your-project.vercel.app/widgets/countdown.html
https://your-project.vercel.app/widgets/decorative.html
```

## Step 4: Use in Notion

1. Open your Notion page
2. Type `/embed` and press Enter
3. Paste any widget URL from above
4. Click **Embed link**
5. Resize the widget as needed
6. Enjoy! 🎉

## 🔄 Updating Your Widgets

Whenever you make changes:

```bash
# Stage your changes
git add .

# Commit your changes
git commit -m "Description of your changes"

# Push to GitHub
git push

# Vercel will automatically redeploy!
```

## 🎨 Customization Tips

- Edit HTML files in the `widgets/` folder to customize colors, sizes, or text
- Add more Burmese quotes in `widgets/quotes.html`
- Modify the landing page in `index.html`
- All changes will auto-deploy when you push to GitHub

## ⚙️ Custom Domain (Optional)

To use your own domain:

1. Go to your Vercel project settings
2. Navigate to **Domains**
3. Add your custom domain
4. Follow Vercel's instructions to configure DNS
5. Your widgets will be available at your custom domain!

## 🐛 Troubleshooting

**Widgets not loading in Notion?**
- Make sure your repository is **Public** on GitHub
- Check that the URLs are correct
- Verify that CORS headers are configured (already done in `vercel.json`)

**Deployment failed?**
- Check Vercel deployment logs
- Ensure all files are committed to GitHub
- Verify `vercel.json` configuration is correct

## 📞 Need Help?

- Check the [Vercel Documentation](https://vercel.com/docs)
- Visit [Notion Help Center](https://www.notion.so/help)
- Review the README.md for project information

---

**Congratulations!** 🎉 Your Burmese Notion Widgets are now live and ready to use!
