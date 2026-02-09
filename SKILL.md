---
name: telegram-publisher
description: Publish content to Telegram channels, groups, or chats via Telegram Web. Supports Markdown formatting and file attachments. Use when the user wants to post, publish, or send messages to Telegram, or mentions "发布到 Telegram", "Telegram 发送", or "post to Telegram".
---

# Telegram Publisher

Automates publishing content to Telegram channels, groups, or personal chats using browser automation with proper formatting preservation.

## Quick Start

Basic usage:
```
发布到 Telegram: [你的内容]
```

With file attachment:
```
发布到 Telegram: [你的内容]
附件: /path/to/file.pdf
```

## ⚡ Fast Track (Recommended)

**For scheduled messages** - Use this optimized 3-step flow:

```bash
# 1. Open scheduled channel (loads session automatically)
agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#-1001846396758_scheduled

# 2. Wait 2 seconds and input content
sleep 2
REF=$(agent-browser snapshot -i | grep 'textbox "Broadcast"' | grep -o '@e[0-9]*')
agent-browser click $REF
agent-browser eval "(function() {
const message = \`<b>Your Title</b>

Your content here...

<b>Links:</b>
<a href=\"URL\">Link Text</a>\`;
const box = document.querySelector('[contenteditable=\"true\"]');
if (box) {
    box.innerHTML = message.replace(/\\n/g, '<br>');
    box.dispatchEvent(new Event('input', { bubbles: true }));
    return 'OK';
}
return 'Failed';
})()"

# 3. Press Enter → Select date → Confirm
agent-browser press Enter
sleep 1
# Click date (e.g., 19th)
agent-browser snapshot -i | grep 'button "19"'
agent-browser click @eXX  # Replace XX with actual ref
# Click confirm button
agent-browser snapshot -i | grep 'Send.*at'
agent-browser click @eYY  # Replace YY with actual ref
```

**Why this is faster:**
- ✅ Uses `_scheduled` URL → Press Enter directly triggers time picker
- ✅ No need to right-click send button
- ✅ Minimal wait times (2s + 1s only)
- ✅ Direct element access

## First-Time Setup

**IMPORTANT**: First time using this skill, you need to log in once:

1. Run with `--headed` flag to see browser window
2. Scan QR code with your phone Telegram
3. Session will be saved automatically for future use

After first login, all future uses will be automatic.

## Default Target

**Default channel**: Scheduled messages in channel
- URL: `https://web.telegram.org/a/#-1001846396758_scheduled`
- This publishes to the scheduled messages queue
- Messages can be reviewed before publishing

To change target, replace the chat ID in the URL.

## Instructions

### Step 0: Prepare content with proper link format

**IMPORTANT**: Convert hyperlinks to Telegram Markdown format.

**Supported link formats**:
1. **Markdown links** (recommended): `[文本](URL)`
   - Example: `[All in Typeless](https://t.me/isaiahsystem/1388)`

2. **Plain URLs**: `https://example.com`
   - Will be auto-linked by Telegram

**Convert HTML links**:
- From: `<a href="URL">文本</a>`
- To: `[文本](URL)`

**Example conversion**:
```
Input:
查看 <a href="https://example.com">这篇文章</a>

Output:
查看 [这篇文章](https://example.com)
```

### Step 1: Check for saved session

Check if session file exists:
```bash
ls ~/.claude/telegram-session.json
```

- If exists: Load session with `--state` flag
- If not exists: Use `--headed` flag for first-time login

### Step 2: Open Telegram Web

**Default target** (scheduled messages):
```bash
agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#-1001846396758_scheduled
```

**Custom target**:
```bash
agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#[CHAT_ID]
```

**First time** (need login):
```bash
agent-browser --headed open https://web.telegram.org/a/#-1001846396758_scheduled
```

Wait for user to scan QR code if login is required.

### Step 3: Send message with proper formatting

**METHOD 1: Fast Scheduled Publishing** (⚡ Recommended for scheduled messages)

Use this method when publishing to `_scheduled` channel:

```bash
# 1. Wait minimal time (2s)
sleep 2

# 2. Input content
REF=$(agent-browser snapshot -i | grep 'textbox "Broadcast"' | grep -o '@e[0-9]*')
agent-browser click $REF
agent-browser eval "(function() {
const msg = \`<b>Title</b>\\n\\nContent...\\n\\n<a href=\\\"URL\\\">Link</a>\`;
const box = document.querySelector('[contenteditable=\\\"true\\\"]');
if (box) {
    box.innerHTML = msg.replace(/\\\\n/g, '<br>');
    box.dispatchEvent(new Event('input', { bubbles: true }));
}
})()"

# 3. Press Enter to trigger time picker
agent-browser press Enter
sleep 1

# 4. Select date and confirm
DATE_REF=$(agent-browser snapshot -i | grep 'button "19"' | grep -o '@e[0-9]*')
agent-browser click $DATE_REF
CONFIRM_REF=$(agent-browser snapshot -i | grep 'Send.*at' | grep -o '@e[0-9]*' | head -1)
agent-browser click $CONFIRM_REF
```

**Total time: ~4 seconds** (2s wait + 1s + 1s)

**METHOD 2: Right-click Send Button** (For regular channels)

Use this when NOT using `_scheduled` URL:

```bash
# 1. Wait for page to load
sleep 2

# 2. Get message input box reference
agent-browser snapshot -i | grep "textbox \"Message\""
# Output: textbox "Message" [ref=eXX]

# 3. Click the message box
agent-browser click @eXX

# 4. Use JavaScript to set content (preserves line breaks)
agent-browser eval "(function() {
const message = \`[YOUR_MESSAGE_CONTENT]\`;
const messageBox = document.querySelector('[contenteditable=\"true\"]');
if (messageBox) {
    messageBox.innerHTML = message.replace(/\\n/g, '<br>');
    messageBox.dispatchEvent(new Event('input', { bubbles: true }));
    return 'Success';
}
return 'Failed';
})()"

# 5. Right-click send button for schedule option
agent-browser mouse move 1080 676
agent-browser mouse down right
agent-browser mouse up right
sleep 1

# 6. Click "Schedule Message"
SCHEDULE_REF=$(agent-browser snapshot -i | grep 'Schedule Message' | grep -o '@e[0-9]*')
agent-browser click $SCHEDULE_REF

# 7. Select date and confirm
# (same as Method 1 steps 4)
```

**Total time: ~5-6 seconds**

**Why JavaScript?**
- Direct typing with `agent-browser type` loses line breaks
- Telegram Web uses `contenteditable` div, not textarea
- Setting `innerHTML` with `<br>` tags preserves formatting

### Step 4: Save session (first time only)

After successful login and message send:
```bash
agent-browser state save ~/.claude/telegram-session.json
```

### Step 5: Close browser

```bash
agent-browser close
```

## Complete Workflow Example

```bash
# Check if session exists
if [ -f ~/.claude/telegram-session.json ]; then
    # Use saved session
    agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#-1001846396758_scheduled
else
    # First time - need login
    agent-browser --headed open https://web.telegram.org/a/#-1001846396758_scheduled
    # Wait for user to scan QR code
    echo "Please scan QR code with your phone"
    read -p "Press Enter after logging in..."
fi

# Wait for page load
sleep 2

# Get message box reference
REF=$(agent-browser snapshot -i | grep 'textbox "Message"' | grep -o '@e[0-9]*')

# Click message box
agent-browser click $REF

# Set message content with JavaScript (with proper link formatting)
agent-browser eval "(function() {
const message = \`**插槽系统**

把现在所有新东西和工具都当做插槽插件，最重要的是打造你的 Core Slot 系统，其它只是镶嵌物，随时更删。

比如我的语音插槽迭代：讯飞语音到豆包浏览器语音、到 VoiceNotes 到 Voice Ink 到 Spokenly 到现在的 Typeless，核心系统就是输入层迭代。

**相关链接：**
1. [All in Typeless](https://t.me/isaiahsystem/1388)
2. [两种写作](https://t.me/isaiahsystem/1385)
3. [Dia](https://t.me/isaiahsystem/1440)\`;
const messageBox = document.querySelector('[contenteditable=\"true\"]');
if (messageBox) {
    messageBox.innerHTML = message.replace(/\\n/g, '<br>');
    messageBox.dispatchEvent(new Event('input', { bubbles: true }));
    return 'Success';
}
return 'Failed';
})()"

# Send message
agent-browser press Enter

# Save session if first time
if [ ! -f ~/.claude/telegram-session.json ]; then
    agent-browser state save ~/.claude/telegram-session.json
fi

# Close browser
agent-browser close
```

## Configuration

### Default target

**Channel**: `-1001846396758_scheduled` (scheduled messages queue)
- URL: `https://web.telegram.org/a/#-1001846396758_scheduled`
- Messages go to scheduled queue for review before publishing
- Can set publish time or publish immediately

### Custom targets

To publish to different chats:

1. Open Telegram Web
2. Navigate to your target chat
3. Copy the chat ID from URL: `https://web.telegram.org/a/#[CHAT_ID]`
4. Use that ID in the open command

**Common URL patterns**:
- Regular chat: `#123456789`
- Channel scheduled: `#-1001234567890_scheduled`
- Specific message thread: `#123456789_789`

### Link formatting

**Always use Markdown format for links**:
```
[Link Text](https://example.com)
```

**Examples**:
- `[All in Typeless](https://t.me/isaiahsystem/1388)`
- `[GitHub](https://github.com/user/repo)`
- `[文章标题](https://example.com/article)`

**Do NOT use**:
- HTML: `<a href="URL">text</a>` ❌
- Plain URLs without context (unless intentional)

### Session file location

Session is saved to: `~/.claude/telegram-session.json`

This file contains:
- Cookies
- Local storage
- Session tokens

**Keep this file secure** - it allows access to your Telegram account.

## Troubleshooting

### Login required every time

**Problem**: Session not being saved or loaded

**Solution**:
```bash
# Check if session file exists
ls -la ~/.claude/telegram-session.json

# If exists, make sure to use --state flag
agent-browser --state ~/.claude/telegram-session.json open ...
```

### Line breaks not preserved

**Problem**: Message appears as one long line

**Solution**: Use JavaScript method (Step 3) instead of `agent-browser type`

### Links not clickable

**Problem**: Links appear as plain text

**Solution**: Use Markdown format `[text](URL)` instead of HTML or plain URLs

### Message box not found

**Problem**: `textbox "Message"` not in snapshot

**Solution**:
```bash
# Wait longer for page to load
sleep 5

# Check full snapshot
agent-browser snapshot -i

# Look for contenteditable element
agent-browser eval "document.querySelector('[contenteditable=\"true\"]')"
```

### QR code expired

**Problem**: QR code shows "expired" message

**Solution**:
```bash
# Reload page
agent-browser reload

# Wait for new QR code
sleep 2
```

## Best Practices

1. **Always use --headed flag**: Helps debug issues and see what's happening
2. **Save session after first login**: Avoids repeated logins
3. **Use JavaScript for content**: Preserves formatting correctly
4. **Wait for page load**: Add `sleep 2` after opening page
5. **Check snapshot first**: Verify elements exist before interacting

## Security Notes

- Session file contains authentication tokens
- Keep `~/.claude/telegram-session.json` secure
- Don't share session file with others
- Session expires after ~1 year of inactivity
- Can revoke session from Telegram app: Settings > Devices

## Related Skills

- `agent-browser`: Core browser automation skill
- `social-post`: For posting to other social platforms
- `baoyu-post-to-x`: For posting to X/Twitter

---

**Created**: 2026-02-09
**Updated**: 2026-02-09
**Version**: 2.1.0
**Author**: Claude Code Skill Writer

**Changelog**:
- v2.1.0: Updated default target to scheduled messages, added link formatting guide
- v2.0.0: Added session management and JavaScript-based formatting
- v1.0.0: Initial release
