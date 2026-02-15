# How to Push Your Project to GitHub

Since Git is not currently installed or recognized in your terminal, you will need to do this part manually.

## Step 1: Install Git (If not installed)
1. Download Git from [git-scm.com](https://git-scm.com/downloads).
2. Install it (select default options).
3. **Restart your terminal** or computer to ensure the `git` command is recognized.

## Step 2: Create a Repository on GitHub
1. Log in to [GitHub](https://github.com).
2. Click the **+** icon in the top-right and select **New repository**.
3. Name it `student-skill-platform`.
4. Click **Create repository**.
5. Copy the URL provided (e.g., `https://github.com/YOUR_USERNAME/student-skill-platform.git`).

## Step 3: Upload Your Code
Open your terminal (PowerShell or Command Prompt) and run these commands inside the `student-skill-platform` folder:

```powershell
# 1. Initialize Git
git init

# 2. Add all files
git add .

# 3. Commit files
git commit -m "Initial MVP release"

# 4. Rename branch to main
git branch -M main

# 5. Link your GitHub repository (Replace URL with your actual link)
git remote add origin https://github.com/YOUR_USERNAME/student-skill-platform.git

# 6. Push to GitHub
git push -u origin main
```

## Troubleshooting
- If `git` is still not found, search for "Edit the system environment variables" in Windows, find `Path`, and ensure the path to `git.exe` is added (usually `C:\Program Files\Git\cmd`).
