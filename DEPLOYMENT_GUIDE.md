# GitHub Deployment Guide 🚀

Your portfolio is ready to be deployed! Follow these steps to upload to GitHub and host it on GitHub Pages.

## ✅ Already Completed

- [x] Git repository initialized
- [x] Files committed to local repository
- [x] README.md created
- [x] .gitignore configured

## 📋 Step-by-Step Deployment Instructions

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in to your account
2. Click the **"+"** button in the top-right corner
3. Select **"New repository"**
4. Fill in the repository details:
   - **Repository name**: `portfolio` (or any name you prefer)
   - **Description**: "My interactive portfolio website"
   - **Visibility**: Public (required for free GitHub Pages)
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click **"Create repository"**

### Step 2: Connect Your Local Repository to GitHub

After creating the repository, GitHub will show you some commands. You'll need to run these in PowerShell:

1. Open **PowerShell** or **Command Prompt**
2. Navigate to your project folder:
   ```powershell
   cd "c:\Users\ASUS\OneDrive\Documents\resume"
   ```

3. Add the GitHub repository as remote (replace `YOUR_USERNAME` with your actual GitHub username):
   ```powershell
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   ```

4. Rename the main branch to `main` (GitHub's default):
   ```powershell
   git branch -M main
   ```

5. Push your code to GitHub:
   ```powershell
   git push -u origin main
   ```

   > You may be prompted to log in to GitHub. Follow the authentication prompts.

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub: `https://github.com/YOUR_USERNAME/portfolio`
2. Click on **"Settings"** tab (top menu)
3. Scroll down and click **"Pages"** in the left sidebar
4. Under **"Source"**:
   - Select **"Deploy from a branch"**
   - Choose **"main"** branch
   - Select **"/ (root)"** folder
5. Click **"Save"**

### Step 4: Wait for Deployment

- GitHub will automatically build and deploy your site
- This usually takes 1-2 minutes
- You'll see a message: "Your site is live at https://YOUR_USERNAME.github.io/portfolio/"

### Step 5: Access Your Live Website

Your portfolio will be available at:
```
https://YOUR_USERNAME.github.io/portfolio/
```

> [!TIP]
> Bookmark this URL and share it on your resume, LinkedIn, and other professional profiles!

## 🔄 Making Updates in the Future

When you want to update your portfolio:

1. Make your changes to the HTML, CSS, or JS files
2. Open PowerShell in your project folder
3. Run these commands:
   ```powershell
   git add .
   git commit -m "Description of your changes"
   git push
   ```
4. GitHub Pages will automatically update within 1-2 minutes

## 🛠️ Quick Commands Reference

```powershell
# Navigate to project
cd "c:\Users\ASUS\OneDrive\Documents\resume"

# Check status
git status

# Add all changes
git add .

# Commit changes
git commit -m "Your commit message"

# Push to GitHub
git push

# View remote URL
git remote -v
```

## 🎯 Custom Domain (Optional)

If you want to use a custom domain (like `www.yourname.com`):

1. Buy a domain from a registrar (Namecheap, GoDaddy, etc.)
2. In GitHub Settings → Pages, add your custom domain
3. Update your domain's DNS settings to point to GitHub Pages
4. GitHub will provide specific DNS records to add

## ⚡ Troubleshooting

### Authentication Issues
If you have trouble pushing:
- You may need to create a Personal Access Token (PAT)
- Go to GitHub Settings → Developer settings → Personal access tokens
- Generate a new token with `repo` permissions
- Use this token as your password when prompted

### "Permission denied" Error
- Make sure you're using the correct GitHub username
- Check that you have write access to the repository

### Site Not Loading
- Wait 2-3 minutes after enabling Pages
- Check that the repository is Public
- Verify the branch and folder settings in Pages configuration

## 📞 Need Help?

If you encounter any issues, I'm here to help! Just let me know what error message you're seeing.

---

**Ready to go live?** Follow the steps above and your portfolio will be on the web! 🌐
