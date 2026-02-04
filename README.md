# Dirt Jockey Marketplace

A materials marketplace for buying and selling bulk dirt, gravel, and aggregate materials.

## 🚀 Quick Deploy to Vercel

### Step 1: Download this folder
Download all the files in this deployment package.

### Step 2: Create GitHub Repository
1. Go to https://github.com/new
2. Name it: `dirt-jockey-marketplace`
3. Make it Public or Private (your choice)
4. Click "Create repository"

### Step 3: Upload Files to GitHub
**Option A - Using GitHub Web Interface (Easiest):**
1. On your new repository page, click "uploading an existing file"
2. Drag and drop ALL the files from this folder (including the hidden .gitignore)
3. Click "Commit changes"

**Option B - Using Git (If you know Git):**
```bash
cd dirt-jockey-deploy
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/dirt-jockey-marketplace.git
git push -u origin main
```

### Step 4: Deploy to Vercel
1. Go to https://vercel.com/signup (sign up with your GitHub account)
2. Click "New Project"
3. Import your `dirt-jockey-marketplace` repository
4. Vercel will auto-detect it's a Vite project
5. Click "Deploy"
6. Wait 2-3 minutes... Done! 🎉

You'll get a live URL like: `https://dirt-jockey-marketplace.vercel.app`

## 🔧 Local Development (Optional)

If you want to run it locally first:

```bash
npm install
npm run dev
```

Then open http://localhost:5173

## 📝 What's Included

- ✅ Full Dirt Jockey marketplace app
- ✅ Buyer and seller flows
- ✅ Bidding system
- ✅ Messaging interface
- ✅ Dashboard
- ✅ Create listing form
- ✅ Your product images
- ✅ Mobile responsive design

## 🎨 Customization

- **Colors**: Edit `src/App.jsx` - search for color codes
- **Images**: Replace files in `public/images/`
- **Content**: Edit `src/App.jsx`

## 💡 Need Help?

If you get stuck, you can:
1. Check Vercel's documentation: https://vercel.com/docs
2. Ask Claude for help with any specific issues
3. The deployment should "just work" - Vercel handles everything automatically!
