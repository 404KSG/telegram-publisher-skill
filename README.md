# Telegram Publisher Skill

A Claude Code skill for automating content publishing to Telegram channels, groups, and chats using browser automation.

## Features

- ✅ **Fast Publishing**: Optimized workflow (~4 seconds for scheduled messages)
- ✅ **Format Preservation**: Maintains line breaks, bold text, and hyperlinks
- ✅ **Session Management**: Login once, use forever
- ✅ **Scheduled Messages**: Set publish time up to years in advance
- ✅ **HTML/Markdown Support**: Automatic format conversion
- ✅ **Multiple Targets**: Channels, groups, personal chats

## Quick Start

### Installation

```bash
# Install to global skills directory
mkdir -p ~/.claude/skills/telegram-publisher
curl -o ~/.claude/skills/telegram-publisher/SKILL.md \
  https://raw.githubusercontent.com/404KSG/telegram-publisher-skill/main/SKILL.md
```

### First-Time Setup

1. **Login to Telegram Web** (one-time only):
```bash
agent-browser --headed open https://web.telegram.org/a/
# Scan QR code with your phone
agent-browser state save ~/.claude/telegram-session.json
agent-browser close
```

2. **Test the skill**:
```
User: "发布到 Telegram: Hello World!"
Claude: [Automatically publishes to your default channel]
```

## Usage

### Basic Publishing

```
发布到 Telegram: Your message here
```

### With Formatting

```
发布到 Telegram:

**Bold Title**

Your content with *italic* and **bold** text.

**Links:**
- [Link Text](https://example.com)
```

### From Roam Research

```
((block-uid)) 请发布这个内容
```

Claude will automatically:
1. Query the Roam block
2. Extract Structure Notes content
3. Publish to Telegram

## Configuration

### Default Target

By default, messages are published to the scheduled messages queue:
- URL: `https://web.telegram.org/a/#-1001846396758_scheduled`
- Messages can be reviewed before publishing
- Set custom publish time

### Custom Target

To change the default channel, edit `SKILL.md` and replace the chat ID in the URL.

To find your chat ID:
1. Open Telegram Web
2. Navigate to your target chat
3. Copy the number from URL: `https://web.telegram.org/a/#[CHAT_ID]`

## Requirements

- [Claude Code](https://github.com/anthropics/claude-code)
- [agent-browser skill](https://github.com/PleasePrompto/agent-browser)
- Telegram account

## How It Works

1. **Browser Automation**: Uses agent-browser to control Telegram Web
2. **Session Persistence**: Saves login session to avoid repeated logins
3. **Format Conversion**: Converts Markdown to Telegram HTML
4. **Smart Scheduling**: Optimized workflow for scheduled messages

## Performance

- **Scheduled messages**: ~4 seconds
- **Instant messages**: ~3 seconds
- **With file upload**: ~6-8 seconds

## Troubleshooting

### Login Required Every Time

Make sure session file exists:
```bash
ls ~/.claude/telegram-session.json
```

If missing, save session after first login:
```bash
agent-browser state save ~/.claude/telegram-session.json
```

### Line Breaks Not Preserved

The skill uses JavaScript injection to preserve formatting. If line breaks are lost, check that you're using the latest version of the skill.

### Links Not Clickable

Use Markdown format for links:
```
[Link Text](https://example.com)
```

Not HTML:
```html
<a href="https://example.com">Link Text</a>
```

## Examples

### Example 1: Simple Message

```
User: "发布到 Telegram: 今天完成了新功能开发 🎉"
Claude: [Publishes message to scheduled queue]
```

### Example 2: Formatted Content

```
User: "发布到 Telegram:

**重要更新**

- 修复了登录 bug
- 优化了性能
- 添加了新功能

详情见: [GitHub](https://github.com/user/repo)"

Claude: [Publishes with proper formatting and clickable link]
```

### Example 3: From Roam Research

```
User: "((iVTqG_YeE)) 请发布这个内容"
Claude: [Queries Roam, extracts Structure Notes, publishes to Telegram]
```

## Advanced Usage

### Custom Scheduled Time

The skill automatically sets scheduled time to 10 days from now. To customize:

1. Edit the date selection in the workflow
2. Or manually adjust after scheduling in Telegram Web

### Multiple Channels

To publish to multiple channels, invoke the skill multiple times with different target URLs.

## Security

- Session file (`~/.claude/telegram-session.json`) contains authentication tokens
- Keep this file secure and don't share it
- Session expires after ~1 year of inactivity
- Can revoke session from Telegram app: Settings > Devices

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Author

Created by Claude Sonnet 4.5 with human guidance.

## Related Skills

- [agent-browser](https://github.com/PleasePrompto/agent-browser) - Browser automation
- [roam-research](https://github.com/404KSG/roam-research-skill) - Roam Research integration
- [social-post](https://github.com/404KSG/social-post-skill) - Multi-platform posting

## Changelog

### v2.1.0 (2026-02-09)
- Updated default target to scheduled messages
- Added link formatting guide
- Optimized workflow for faster publishing

### v2.0.0 (2026-02-09)
- Added session management
- JavaScript-based formatting for line break preservation
- Scheduled message support

### v1.0.0 (2026-02-09)
- Initial release
- Basic publishing functionality
