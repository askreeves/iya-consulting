# GitHub Setup Guide for IYA Consulting Website

## 🚀 Quick Setup (3 steps)

### Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Name: `iya-consulting`
3. Description: "IYA Consulting - Ethical AI for African Non-Profits"
4. Make it **Private** or **Public** (your choice)
5. Click "Create Repository"

### Step 2: Connect Local Repo to GitHub

```bash
# Navigate to your iya-consulting directory
cd /root/mcp-project/data/iya-consulting

# Add GitHub as remote
git remote add origin https://github.com/[YOUR-USERNAME]/iya-consulting.git

# Set main branch
git branch -M main

# Push initial commit
git push -u origin main
```

### Step 3: Set Up Auto-Deploy Webhook

Once your repo is on GitHub:

1. Go to your repo → Settings → Webhooks
2. Click "Add webhook"
3. **Payload URL:** `http://46.62.235.178:9000/github/iya-deploy`
4. **Content type:** `application/json`
5. **Events:** Select "Just the push event"
6. Click "Add webhook"

---

## 🔄 How It Works

```
You edit HTML → git push → GitHub webhook triggers → Server updates → Website refreshes
```

## 📝 Daily Workflow

### Making Updates

```bash
# 1. Make changes to index.html
nano index.html

# 2. Check what changed
git status

# 3. Stage changes
git add .

# 4. Commit with message
git commit -m "Update: Added new features to homepage"

# 5. Push to GitHub
git push origin main
```

**That's it!** Your website updates automatically within 30 seconds.

### Common Commands

```bash
# View commit history
git log

# Check repo status
git status

# See what changed
git diff

# Undo last commit (before push)
git reset --soft HEAD~1

# Create new branch for features
git checkout -b feature/new-section
git push origin feature/new-section
```

## 🚀 Deployment Webhook Details

The webhook automatically:
- ✅ Pulls latest code from GitHub
- ✅ Updates the Docker container
- ✅ Restarts nginx with new content
- ✅ No downtime
- ✅ Takes ~30 seconds

## 🔐 GitHub Token Setup (If Needed)

If you need authentication:

1. Go to GitHub → Settings → Developer settings → Personal access tokens
2. Create new token with `repo` scope
3. Copy token
4. Use in git commands:

```bash
git remote set-url origin https://[TOKEN]@github.com/[USERNAME]/iya-consulting.git
```

---

## 📞 Troubleshooting

**Webhook not triggering?**
- Check webhook in GitHub settings
- Verify server can receive requests
- Check logs: `docker logs iya-consulting`

**Push rejected?**
```bash
git pull origin main
# resolve conflicts if any
git push origin main
```

**Want to test locally first?**
```bash
# Open index.html directly in browser
open index.html
# Or use Python server
python -m http.server 8000
# Visit http://localhost:8000
```

---

## 📚 Resources

- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [GitHub Guides](https://guides.github.com/)
- [Webhooks Documentation](https://docs.github.com/en/developers/webhooks-and-events/webhooks)

---

**Next Steps:**
1. Create repo on GitHub
2. Update the webhook URL in your repo settings
3. Push your first update!
4. Watch your website auto-deploy 🚀

Questions? Check the main README.md for more info!
