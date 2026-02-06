# URGENT FIX - Vercel Deployment Issue

## Problem:
404 Error aa raha hai kyunki files `portfolio` folder ke andar hain

## ✅ SOLUTION - 2 Options:

### Option 1: Root Directory Change (RECOMMENDED)

1. **Vercel Dashboard pe jao**
   - Project Settings → General
   - **Root Directory** mein change karo:
     - Current: `./`
     - Change to: `portfolio`
   - Save karo
   - Redeploy karo

### Option 2: Files Ko Root Mein Move Karo

**GitHub pe jake:**
1. `portfolio` folder open karo
2. Har file ko select karke root mein move karo:
   - index.html
   - styles.css
   - script.js
   - profile.jpg
   - vercel.json
   - README.md

**Ya seedha GitHub pe edit karo:**

1. Click on `portfolio` folder
2. Upar right mein 3 dots (...) → Delete directory
3. Phir root mein sab files upload karo again

---

## 🚀 FASTEST FIX (GitHub Web Interface):

1. Go to: https://github.com/Yash-muramkar/yash-portfolio/tree/main/portfolio
2. Open each file (index.html, styles.css, etc.)
3. Click "Copy raw file" button
4. Go back to root: https://github.com/Yash-muramkar/yash-portfolio
5. Click "Add file" → "Create new file"
6. Paste filename and content
7. Commit
8. Repeat for all files
9. Delete `portfolio` folder

---

## ⚡ EASIEST METHOD - Download & Re-upload:

1. **Download Files from GitHub:**
   - Click on `portfolio` folder
   - Download each file (index.html, styles.css, script.js, profile.jpg, vercel.json)

2. **Upload to Root:**
   - Go back to repository root
   - Click "Add file" → "Upload files"
   - Upload all downloaded files
   - Commit

3. **Delete portfolio folder:**
   - Click on `portfolio` folder
   - Click ... (3 dots) → Delete directory
   - Commit changes

---

## 📁 Correct Structure Should Be:

```
yash-portfolio/
├── index.html
├── styles.css
├── script.js
├── profile.jpg
├── vercel.json
└── README.md
```

**NOT:**
```
yash-portfolio/
└── portfolio/
    ├── index.html
    ├── styles.css
    └── ...
```

---

## After Fix:

1. Vercel automatically redeploy karega
2. Wait 30 seconds
3. Refresh your website
4. ✅ Done!

---

**Current Issue:** Files are in `portfolio/` subfolder
**Fix:** Move all files to root directory OR change Root Directory in Vercel settings to `portfolio`
