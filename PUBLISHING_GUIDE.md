# 📘 Complete Guide: Publishing to GitHub Pages

## Overview
This guide will help you publish the MSU-IIT Exchange Program flyer to GitHub Pages for **FREE** hosting with a custom URL.

---

## 🎯 Step-by-Step Instructions

### Step 1: Create a GitHub Account (if you don't have one)

1. Go to [https://github.com](https://github.com)
2. Click **Sign up**
3. Follow the registration process
4. Verify your email address

---

### Step 2: Create a New Repository

1. Log in to GitHub
2. Click the **+** icon in the top-right corner
3. Select **New repository**
4. Fill in the details:
   - **Repository name**: `msuiit-exchange-program` (or any name you prefer)
   - **Description**: "International Student Exchange Program - MSU-IIT College of Computer Studies"
   - **Visibility**: Choose **Public** (required for free GitHub Pages)
   - ✅ Check **Add a README file** (optional, we have our own)
   - Click **Create repository**

---

### Step 3: Upload Files to GitHub

#### Option A: Using GitHub Web Interface (Easiest)

1. In your new repository, click **Add file** → **Upload files**
2. Drag and drop or select these files:
   - `index.html`
   - `MSU-IIT_Exchange_Program_Flyer.pdf`
   - `README.md`
   - `.gitignore`
3. Add a commit message: "Initial commit - Exchange program flyer"
4. Click **Commit changes**

#### Option B: Using Git Command Line

```bash
# Navigate to your project folder
cd /path/to/your/folder

# Initialize git repository
git init

# Add all files
git add .

# Commit the files
git commit -m "Initial commit - Exchange program flyer"

# Add your GitHub repository as remote (replace YOUR-USERNAME and REPO-NAME)
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

### Step 4: Enable GitHub Pages

1. In your repository, go to **Settings** (top menu)
2. Scroll down to **Pages** (left sidebar under "Code and automation")
3. Under **Source**, select:
   - Branch: **main** (or **master**)
   - Folder: **/ (root)**
4. Click **Save**
5. Wait 1-2 minutes for deployment

---

### Step 5: Access Your Published Site

Your flyer will be available at:
```
https://YOUR-USERNAME.github.io/msuiit-exchange-program/
```

**Example:**
- If your username is `msuiit-ccs`
- Your site will be: `https://msuiit-ccs.github.io/msuiit-exchange-program/`

---

## 🎨 Customization Options

### Update the README.md URLs

After publishing, update the README.md file with your actual URLs:

```markdown
## 📥 Downloads

- [View Interactive Flyer](https://YOUR-USERNAME.github.io/msuiit-exchange-program/)
- [Download PDF Flyer](https://YOUR-USERNAME.github.io/msuiit-exchange-program/MSU-IIT_Exchange_Program_Flyer.pdf)
```

---

## 🔧 Making Updates

### To update the flyer after changes:

#### Using GitHub Web Interface:
1. Click on the file you want to edit
2. Click the pencil icon (✏️) to edit
3. Make your changes
4. Scroll down and click **Commit changes**
5. Changes will be live in 1-2 minutes

#### Using Git Command Line:
```bash
# Make your changes to files locally
# Then commit and push

git add .
git commit -m "Update flyer content"
git push origin main
```

---

## 🌐 Custom Domain (Optional)

If you want to use a custom domain (e.g., `exchange.msuiit.edu.ph`):

1. Go to repository **Settings** → **Pages**
2. Under **Custom domain**, enter your domain
3. Configure DNS settings at your domain provider:
   - Add a CNAME record pointing to `YOUR-USERNAME.github.io`
4. Enable **Enforce HTTPS** (recommended)

---

## 📊 Analytics (Optional)

To track visitors, you can add Google Analytics:

1. Get a Google Analytics tracking code
2. Add it to `index.html` before the closing `</head>` tag:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## 🔒 Security Notes

- Never commit sensitive information (passwords, API keys, personal data)
- Use `.gitignore` to exclude sensitive files
- The repository should be PUBLIC for free GitHub Pages hosting
- For private hosting, consider GitHub Pro or other hosting services

---

## ✅ Checklist

Before going live, verify:

- [ ] All contact information is correct
- [ ] College Dean and Coordinator names are filled in
- [ ] All links work correctly
- [ ] PDF downloads successfully
- [ ] Site displays properly on mobile devices
- [ ] No typos or grammatical errors

---

## 🆘 Troubleshooting

### Site not loading?
- Wait 2-5 minutes after enabling GitHub Pages
- Check that GitHub Pages is enabled in Settings
- Verify the branch and folder are correct

### PDF not downloading?
- Ensure `MSU-IIT_Exchange_Program_Flyer.pdf` is in the root directory
- Check the file name matches exactly in `index.html`

### Changes not showing?
- Clear your browser cache (Ctrl+Shift+R or Cmd+Shift+R)
- GitHub Pages can take a few minutes to update
- Check your commit was successful

---

## 📞 Additional Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [Markdown Guide](https://www.markdownguide.org/)

---

## 🎉 Success!

Once published, you can share the link:
- On social media
- In email signatures
- On the MSU-IIT CCS website
- In promotional materials
- With partner universities

**Total Cost: $0 (FREE)** ✨

---

*Last updated: January 2026*
