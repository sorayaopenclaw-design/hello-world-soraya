# GitHub and Vercel Integration Setup

## Overview
This document tracks the setup process for GitHub and Vercel integration for OpenClaw deployments.

## Step 1: GitHub Setup

### Status: ⚠️ Authentication Required

**CLI Location:** `/home/node/.openclaw/workspace/.bin/gh`

**Installation:** ✅ Complete (gh v2.67.0)

**Authentication:** ❌ Not logged in

### Setup Instructions:

1. **Login to GitHub via CLI:**
   ```bash
   /home/node/.openclaw/workspace/.bin/gh auth login
   ```
   
   Follow the prompts:
   - Select **GitHub.com**
   - Select **HTTPS** as preferred protocol
   - Select **Login with a web browser** (recommended)
   - Copy the one-time code and press Enter
   - Browser will open - paste the code and authorize

2. **Alternative: Manual Token Creation**
   If CLI login doesn't work:
   - Go to: https://github.com/settings/tokens
   - Click "Generate new token (classic)"
   - Select scopes: `repo`, `workflow`, `read:org`
   - Generate and save the token securely
   - Set it as env variable:
   ```bash
   export GITHUB_TOKEN="your_token_here"
   gh auth login --with-token <<< $GITHUB_TOKEN
   ```

3. **Verify Authentication:**
   ```bash
   /home/node/.openclaw/workspace/.bin/gh auth status
   ```

### Account Information:
- **Email:** sorayaopenclaw@gmail.com
- **Account Status:** Needs verification/creation at github.com

---

## Step 2: Vercel Setup

### Status: ⚠️ Authentication Required

**CLI Location:** `/home/node/.openclaw/workspace/vercel-local/node_modules/.bin/vercel`

**Installation:** ✅ Complete (v50.17.1)

**Authentication:** ❌ Not logged in

### Setup Instructions:

1. **Login to Vercel via CLI:**
   ```bash
   cd /home/node/.openclaw/workspace/vercel-local && npx vercel login
   ```
   
   Follow the prompts:
   - Press Enter to open browser
   - Complete OAuth flow in browser
   - Return to terminal when done

2. **Alternative: Using Token**
   - Go to: https://vercel.com/account/tokens
   - Create a new token (name: "OpenClaw Integration")
   - Copy the token
   - Use it directly:
   ```bash
   cd /home/node/.openclaw/workspace/vercel-local && npx vercel --token YOUR_TOKEN
   ```

3. **Verify Authentication:**
   ```bash
   cd /home/node/.openclaw/workspace/vercel-local && npx vercel whoami
   ```

### Account Information:
- **Email:** sorayaopenclaw@gmail.com
- **Account Status:** Needs verification/creation at vercel.com

---

## Step 3: Hello World Deployment

### Project Structure Created
```
github-vercel-setup/
├── index.html       # Hello World page
├── style.css        # Basic styling
└── README.md        # This file
```

### Deployment Commands

Once authenticated:

1. **Create GitHub Repo:**
   ```bash
   cd /home/node/.openclaw/workspace/github-vercel-setup
   git init
   git add .
   git commit -m "Initial commit"
   /home/node/.openclaw/workspace/.bin/gh repo create hello-world-openclaw --public --source=. --push
   ```

2. **Deploy to Vercel:**
   ```bash
   cd /home/node/.openclaw/workspace/github-vercel-setup
   /home/node/.openclaw/workspace/vercel-local/node_modules/.bin/vercel --yes
   ```

---

## Environment Variables

Create a `.env` file in workspace root (DO NOT COMMIT):
```bash
GITHUB_TOKEN=""
VERCEL_TOKEN=""
```

---

## Quick Reference Commands

```bash
# GitHub
/home/node/.openclaw/workspace/.bin/gh auth status
/home/node/.openclaw/workspace/.bin/gh auth login
/home/node/.openclaw/workspace/.bin/gh repo create <name> --public

# Vercel  
cd /home/node/.openclaw/workspace/vercel-local && npx vercel whoami
cd /home/node/.openclaw/workspace/vercel-local && npx vercel login
cd /home/node/.openclaw/workspace/vercel-local && npx vercel --yes
```

---

## Security Notes

- Tokens should never be committed to git
- Use environment variables for CI/CD automation
- Fine-grained tokens preferred over classic tokens
- Rotate tokens periodically

---

## Next Steps

1. [ ] Complete GitHub authentication
2. [ ] Complete Vercel authentication  
3. [ ] Create GitHub repository
4. [ ] Push Hello World code
5. [ ] Deploy to Vercel
6. [ ] Verify live URL
