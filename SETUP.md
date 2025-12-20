# Discord Interaction Handler - Setup Guide

Getting your interaction handler up and running on your Discord bot.

## Prerequisites

Before you start, make sure you have:

- **Node.js 16.9.0 or higher** - Download from [nodejs.org](https://nodejs.org/)
- **discord.js v13+** - The Discord library we build on
- **A Discord bot token** - From [Discord Developer Portal](https://discord.com/developers/applications)
- **Basic JavaScript knowledge** - This library needs some coding

## Installation

### Option 1: Using npm (Recommended)

Add to your existing bot project:

```bash
npm install discord-interaction-handler
```

### Option 2: From GitHub (Latest Dev Version)

```bash
npm install git+https://github.com/nitii8/discord-interaction-handler.git
```

## Quick Start

Here's a minimal working bot using the interaction handler:

```javascript
const { Client, Intents } = require('discord.js');
const InteractionHandler = require('discord-interaction-handler');

const client = new Client({
  intents: [Intents.FLAGS.GUILDS, Intents.FLAGS.GUILD_MESSAGES]
});

const handler = new InteractionHandler({
  token: process.env.DISCORD_TOKEN,
  commandsDir: './commands'
});

client.on('ready', () => {
  console.log(`Bot logged in as ${client.user.tag}`);
});

client.on('interactionCreate', async (interaction) => {
  await handler.handle(interaction);
});

client.login(process.env.DISCORD_TOKEN);
```

## File Structure

Organize your bot like this for automatic command loading:

```
your-bot/
├── node_modules/
├── commands/
│   ├── admin/
│   │   └── ban.js
│   ├── fun/
│   │   └── ping.js
│   └── moderation/
│       └── mute.js
├── buttons/
│   ├── verify-btn.js
│   └── claim-btn.js
├── menus/
│   └── role-select.js
├── modals/
│   └── apply-form.js
├── .env
├── .gitignore
├── package.json
└── index.js (main bot file)
```

## Configuration

Create a `.env` file in your project root:

```env
DISCORD_TOKEN=your_bot_token_here
DISCORD_CLIENT_ID=your_client_id
DISCORD_GUILD_ID=your_test_guild_id (optional, for testing)
```

### Environment Variables Explained

- **DISCORD_TOKEN**: Your bot's secret token (NEVER share this!)
- **DISCORD_CLIENT_ID**: Application ID from Developer Portal
- **DISCORD_GUILD_ID**: Server ID for testing slash commands (faster than global)

## Creating Commands

### Slash Command Example

Create `commands/fun/ping.js`:

```javascript
module.exports = {
  data: {
    name: 'ping',
    description: 'Responds with pong!',
  },
  execute(interaction) {
    interaction.reply('Pong!');
  }
};
```

### Command with Options

Create `commands/admin/ban.js`:

```javascript
const { SlashCommandBuilder } = require('@discordjs/builders');

module.exports = {
  data: new SlashCommandBuilder()
    .setName('ban')
    .setDescription('Ban a user from the server')
    .addUserOption(option =>
      option
        .setName('user')
        .setDescription('User to ban')
        .setRequired(true)
    )
    .addStringOption(option =>
      option
        .setName('reason')
        .setDescription('Reason for ban')
        .setRequired(false)
    ),
  
  async execute(interaction) {
    const user = interaction.options.getUser('user');
    const reason = interaction.options.getString('reason') || 'No reason provided';
    
    try {
      await interaction.guild.members.ban(user, { reason });
      await interaction.reply(`Banned ${user.tag}. Reason: ${reason}`);
    } catch (error) {
      await interaction.reply('Failed to ban user.');
    }
  }
};
```

## Handling Button Interactions

Create `buttons/verify-btn.js`:

```javascript
module.exports = {
  customId: 'verify_button',
  
  async execute(interaction) {
    const member = interaction.member;
    const verifyRole = interaction.guild.roles.cache.find(r => r.name === 'Verified');
    
    try {
      await member.roles.add(verifyRole);
      await interaction.reply({
        content: 'You\'ve been verified!',
        ephemeral: true // Only you see this
      });
    } catch (error) {
      console.error(error);
    }
  }
};
```

## Select Menu Example

Create `menus/role-select.js`:

```javascript
module.exports = {
  customId: 'role_select',
  
  async execute(interaction) {
    const selectedRole = interaction.values[0];
    const role = interaction.guild.roles.cache.get(selectedRole);
    
    try {
      await interaction.member.roles.add(role);
      await interaction.reply(`Added role: ${role.name}`);
    } catch (error) {
      console.error(error);
    }
  }
};
```

## Modal Form Example

Create `modals/apply-form.js`:

```javascript
module.exports = {
  customId: 'apply_modal',
  
  async execute(interaction) {
    const username = interaction.fields.getTextInput('username_input');
    const experience = interaction.fields.getTextInput('exp_input');
    
    // Send application to a logging channel
    const logChannel = interaction.guild.channels.cache.find(c => c.name === 'applications');
    
    await logChannel.send({
      embeds: [{
        title: 'New Application',
        fields: [
          { name: 'Username', value: username.value },
          { name: 'Experience', value: experience.value }
        ]
      }]
    });
    
    await interaction.reply('Application submitted!');
  }
};
```

## Registering Slash Commands

Slash commands need to be registered globally or per guild. The handler does this automatically on startup.

For faster testing during development, register commands in a single guild:

```javascript
const handler = new InteractionHandler({
  testGuildId: process.env.DISCORD_GUILD_ID // Registers to this guild only
});
```

## Troubleshooting

### Commands not showing up?

1. Restart your bot completely
2. Check that your command file exports the correct structure
3. Make sure `name` and `description` are defined
4. Give the bot `applications.commands` permission

### Interactions not responding?

1. Check that `@discordjs/builders` is installed
2. Verify your `customId` matches between message and handler
3. Make sure the bot can see the interaction events

### Permission denied errors?

1. Go to Discord Developer Portal
2. Under OAuth2 > Scopes, enable `bot`
3. Under Permissions, select what your bot needs
4. Use the generated URL to re-invite your bot

## Common Issues

### "Token is invalid"

Your bot token expired or is wrong. Get a new one from [Developer Portal](https://discord.com/developers/applications).

### "Cannot read property 'cache' of undefined"

The bot isn't fully ready. Make sure interactions run after `client.ready` fires.

### Commands register but don't respond

Check that your `execute` function is async and uses `await interaction.reply()`.

## Best Practices

✅ **Do:**
- Keep token in `.env` file
- Check user permissions before executing commands
- Use ephemeral replies for sensitive info
- Add error handling in every command
- Test in your personal server first

❌ **Don't:**
- Commit `.env` to Git
- Hardcode the bot token
- Use `client.user` before bot is ready
- Ignore errors - log them!
- Run commands from global scope

## Next Steps

1. Create a few simple commands
2. Test them in your server
3. Add error handling
4. Deploy to production
5. Monitor logs for issues

## Need Help?

- Check Discord.js docs: https://discord.js.org/
- Open an issue: https://github.com/nitii8/discord-interaction-handler/issues
- Ask in Discord.js Discord server

Happy coding! ☕
