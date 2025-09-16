# GitHub Pages Upload Guide for Invictus Gym Website

## 🚀 Quick Fix for Images Not Showing

### Step 1: Upload to GitHub Repository

1. **Create a new repository on GitHub:**
   - Go to [GitHub.com](https://github.com)
   - Click "New repository"
   - Name it: `invictus-gym-website`
   - Make it **Public** (required for free GitHub Pages)
   - Don't initialize with README (we already have files)

2. **Upload your files:**
   ```bash
   # In your project folder, run these commands:
   git init
   git add .
   git commit -m "Initial commit - Invictus Gym Website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/invictus-gym-website.git
   git push -u origin main
   ```

### Step 2: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** tab
3. Scroll down to **Pages** section
4. Under **Source**, select **Deploy from a branch**
5. Select **main** branch and **/ (root)** folder
6. Click **Save**
7. Your site will be available at: `https://YOUR_USERNAME.github.io/invictus-gym-website/`

### Step 3: Test Images Locally First

1. Open `test-images.html` in your browser
2. Check if all images load correctly
3. If any show red borders, those images have path issues

## 🔧 Common Image Issues & Solutions

### Issue 1: Case Sensitivity
GitHub Pages is case-sensitive. Make sure:
- File names match exactly (including capitalization)
- Folder names match exactly

### Issue 2: Spaces in Filenames
The file `hero background.jpg` has a space. This can cause issues. Consider renaming to `hero-background.jpg`:

```bash
# Rename the file
ren "images\Logo\hero background.jpg" "images\Logo\hero-background.jpg"
```

Then update the HTML:
```html
<!-- Change this: -->
<img src="images/Logo/hero background.jpg" alt="...">

<!-- To this: -->
<img src="images/Logo/hero-background.jpg" alt="...">
```

### Issue 3: File Size
Large images can cause slow loading. Optimize images:
- Compress images using online tools
- Use WebP format for better compression
- Keep images under 500KB each

## 📁 Current File Structure
```
invictus-gym-website/
├── index.html
├── styles.css
├── script.js
├── README.md
├── .gitignore
├── test-images.html
├── images/
│   ├── IMG-20250916-WA0159.jpg
│   ├── IMG-20250916-WA0160.jpg
│   ├── IMG-20250916-WA0161.jpg
│   ├── IMG-20250916-WA0162.jpg
│   ├── IMG-20250916-WA0163.jpg
│   ├── IMG-20250916-WA0164.jpg
│   ├── IMG-20250916-WA0165.jpg
│   └── Logo/
│       ├── logo.jpg
│       ├── hero background.jpg  ← Has space in name
│       ├── IMG-20250916-WA0179.jpg
│       ├── IMG-20250916-WA0180.jpg
│       └── IMG-20250916-WA0182.jpg
```

## 🛠️ Quick Fixes to Apply

### Fix 1: Rename Hero Background Image
```bash
# In your project folder:
ren "images\Logo\hero background.jpg" "images\Logo\hero-background.jpg"
```

### Fix 2: Update HTML Reference
Update `index.html` line 129:
```html
<!-- Change from: -->
<img src="images/Logo/hero background.jpg" alt="Invictus Gym - Premium Fitness Facilities" class="hero-bg-img">

<!-- To: -->
<img src="images/Logo/hero-background.jpg" alt="Invictus Gym - Premium Fitness Facilities" class="hero-bg-img">
```

## 🧪 Testing Your Upload

1. **Local Test:** Open `test-images.html` in browser
2. **GitHub Test:** After upload, visit your GitHub Pages URL
3. **Check Console:** Press F12 → Console tab to see any errors

## 📞 If Images Still Don't Show

1. **Check file paths** - Make sure they match exactly
2. **Check file names** - No spaces, correct capitalization
3. **Check file sizes** - Large files may timeout
4. **Check GitHub Pages status** - Wait 5-10 minutes after enabling
5. **Clear browser cache** - Hard refresh (Ctrl+F5)

## 🎯 Expected Result

After following these steps, your website should be live at:
`https://YOUR_USERNAME.github.io/invictus-gym-website/`

All images should load correctly and the site should work perfectly!
