# Protocol: Ether - Gemini 3 Flash (Medium Thinking)

## 🧠 System Specifications
- **Model:** Gemini 3 Flash Preview
- **Thinking Mode:** Medium (Balanced Speed/Intellect)
- **Features:** Automated API Key Recovery, Persistent Memory

## 🚀 Deployment (24/7 Uptime)

**Replit is no longer recommended** as it blocks connections. Use a cloud provider with the included Dockerfile.

### Recommended: Railway or Render
1. Upload this folder to a private **GitHub Repository**.
2. Go to [Railway.app](https://railway.app) or [Render.com](https://render.com).
3. Create a New Project from your GitHub Repo.
4. **Environment Variables:**
   - `DISCORD_TOKEN`: Your Discord Bot Token
   - `API_KEY`: Your Google Gemini API Key
5. Deploy. It will detect the `Dockerfile` and run forever.

### 🆘 Self-Healing (Quota Refill)
If your API key runs out (Error 429), the bot will **DM you**. 
Simply reply to the bot's DM with a new API Key, and it will hot-swap it without restarting.
