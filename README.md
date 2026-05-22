# Template Labs Bot

Discord bot for the Template Labs server. All commands are slash commands.

## Commands

| Command | Description | Permission Required |
|---------|-------------|---------------------|
| `/purge <amount>` | Deletes 1–100 messages from the channel | Manage Messages |

---

## Setup

### 1. Create a Discord Application

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application** → name it `Template Labs Bot`
3. Go to **Bot** → click **Add Bot**
4. Under **Token**, click **Reset Token** and copy it
5. Enable **Message Content Intent** under Privileged Gateway Intents
6. Copy your **Application ID** from the General Information tab

### 2. Invite the Bot to Your Server

Build this URL and open it in your browser (replace `CLIENT_ID`):

```
https://discord.com/oauth2/authorize?client_id=CLIENT_ID&permissions=8192&scope=bot+applications.commands
```

`8192` is the `MANAGE_MESSAGES` permission needed for `/purge`.

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```
DISCORD_TOKEN=   # Bot token from Developer Portal
CLIENT_ID=       # Application ID from Developer Portal
GUILD_ID=        # Right-click your server icon → Copy Server ID
```

### 4. Deploy Slash Commands

Run this once (or any time you add/update commands):

```bash
npm run deploy
```

### 5. Start the Bot

```bash
npm start
```

---

## Railway Deployment

1. Push this repo to GitHub
2. In [Railway](https://railway.app), click **New Project → Deploy from GitHub repo**
3. Select your repo
4. Go to **Variables** and add `DISCORD_TOKEN`, `CLIENT_ID`, and `GUILD_ID`
5. Railway will auto-deploy on every push to `main`

> **One-time step:** After first deploy, run `npm run deploy` locally to register your slash commands with Discord.

---

## Adding New Commands

1. Create a new file in `src/commands/`, e.g. `src/commands/ping.js`
2. Follow the same structure as `purge.js` (export `data` and `execute`)
3. Run `npm run deploy` to register the new command with Discord
4. Restart the bot
