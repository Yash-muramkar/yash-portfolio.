# Yash Muramkar - Portfolio Website

## 🚀 Quick Setup Guide for Vercel Deployment

### Files in Your Portfolio Folder:
1. ✅ index.html
2. ✅ styles.css
3. ✅ script.js
4. ✅ profile.jpg
5. ✅ vercel.json (IMPORTANT - just created)
6. ✅ README.md (this file)

---

## 📝 Steps to Deploy on Vercel:

### Option 1: Upload Files Directly to Vercel (Easiest)

1. **Go to Vercel Dashboard**
   - Visit: https://vercel.com/
   - Click "Add New Project"

2. **Upload Your Portfolio**
   - Click "Browse" or drag and drop your portfolio folder
   - Or select individual files:
     - index.html
     - styles.css
     - script.js
     - profile.jpg
     - vercel.json

3. **Deploy**
   - Click "Deploy"
   - Wait for deployment to complete
   - Your site will be live!

---

### Option 2: Using GitHub (If you have GitHub Desktop)

1. **Open GitHub Desktop**
   - File → Add Local Repository
   - Choose: C:\Users\yashm\portfolio
   - Click "Create Repository"

2. **Commit Files**
   - Check all files in the left panel
   - Write commit message: "Initial portfolio commit"
   - Click "Commit to main"

3. **Push to GitHub**
   - Click "Publish repository"
   - Repository name: yash-portfolio
   - Click "Publish Repository"

4. **Connect to Vercel**
   - Go to Vercel Dashboard
   - Click "Add New Project"
   - Import from GitHub
   - Select "yash-portfolio"
   - Click "Deploy"

---

### Option 3: Manual GitHub Upload (No Git Software Needed)

1. **Go to Your GitHub Repository**
   - Visit: https://github.com/Yash-muramkar/yash-portfolio

2. **Upload Files**
   - Click "Add file" → "Upload files"
   - Drag and drop ALL these files:
     - index.html
     - styles.css
     - script.js
     - profile.jpg
     - vercel.json
     - README.md

3. **Commit Changes**
   - Write commit message: "Add portfolio files"
   - Click "Commit changes"

4. **Deploy on Vercel**
   - Go to Vercel Dashboard: https://vercel.com/
   - Click "Add New Project"
   - Click "Import Git Repository"
   - Select your GitHub repository: yash-portfolio
   - Click "Deploy"

---

## 🔧 Important Files Explanation:

### vercel.json
This file tells Vercel how to handle your website. It makes sure all routes go to index.html (fixes the 404 error).

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## 📁 Project Structure:

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript functionality
├── profile.jpg         # Your photo
├── vercel.json         # Vercel configuration
└── README.md           # This file
```

---

## ✅ Checklist Before Deploying:

- [ ] All files are in the portfolio folder
- [ ] vercel.json file is present
- [ ] profile.jpg image is uploaded
- [ ] Tested website locally (opened index.html in browser)

---

## 🌐 After Deployment:

Your website will be live at:
- `https://yash-portfolio.vercel.app` (or similar)
- You can add a custom domain later from Vercel settings

---

## 💡 Tips:

1. **To Update Website**: Just upload new files to GitHub, Vercel will auto-deploy
2. **Custom Domain**: Go to Vercel → Project Settings → Domains
3. **Analytics**: Enable analytics in Vercel dashboard for visitor stats

---

## 📧 Contact Form:

The contact form currently uses `mailto:` which opens the email client. 
To receive messages directly to your email, follow the EmailJS setup in the original README.

---

## 🎨 Features:

- ✨ Modern gradient design
- 📱 Fully responsive
- 🎯 Smooth scrolling navigation
- 💼 Projects showcase
- 📊 Skills visualization
- 📬 Contact form
- 🖼️ Profile image integration

---

**Made with ❤️ by Yash Muramkar**
