# /test-site — AI-Driven Exploratory Web Testing for Claude Code

A Claude Code skill that turns Claude into an expert QA tester. Give it a URL and credentials, and it will:

1. **Browse** the site using Playwright MCP (headless browser)
2. **See** each page via screenshots and visual AI analysis
3. **Interact** with buttons, forms, navigation like a real user
4. **Find bugs** — broken images, JS errors, security issues, layout problems
5. **Generate** a structured test report as a Feishu (Lark) Bitable

## Quick Start

### 1. Install Playwright MCP

```bash
claude mcp add --scope user playwright -- npx -y @playwright/mcp@latest --headless
```

### 2. Install the Skill

Copy `test-site.md` to your Claude Code commands directory:

```bash
cp test-site.md ~/.claude/commands/test-site.md
```

### 3. Use It

```
/test-site https://your-app.com 账号:user@email.com 密码:yourpassword
```

Claude will automatically:
- Discover all pages and routes
- Test each page visually
- Check for JS errors, broken resources, security issues
- Generate a Feishu Bitable report with full test cases

## What It Tests

| Category | Checks |
|----------|--------|
| **Pages** | All routes load correctly, proper titles, no blank pages |
| **Visual** | Layout, alignment, broken images, empty states, i18n |
| **Interactions** | Buttons, forms, navigation, search, CRUD operations |
| **Errors** | Console errors, network failures, WebSocket issues |
| **Security** | Exposed passwords, private IP leaks, unprotected routes |
| **Performance** | Page load times, resource loading |

## Report Format

Generates a Feishu Bitable with columns:
- 用例名称 / 编号 / 模块 / 优先级 / 测试标题
- 测试步骤 / 预期结果 / 实际结果 / 状态 / Bug描述

Bug priorities:
- **P0** 🔴 Core functionality broken, security issues
- **P1** 🟡 Feature degraded, resource loading failures
- **P2** 🟢 Cosmetic, minor UX issues

## Configuration

### Feishu API (for report generation)

Edit the Feishu credentials in `test-site.md`:

```
appId: your_feishu_app_id
appSecret: your_feishu_app_secret
```

The skill will create a bitable and grant you full access permissions.

### Custom Feishu User

Update the `member_id` in the permissions section to your own Feishu Open ID:

```
"member_id": "ou_your_open_id_here"
```

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI
- [Playwright MCP](https://www.npmjs.com/package/@playwright/mcp) server
- Feishu/Lark app credentials (for report generation)

## How It Works

Unlike traditional Playwright test scripts that rely on fixed CSS selectors:

1. **Visual AI**: Claude takes screenshots and reads them to understand what's on screen
2. **Adaptive**: No pre-written selectors — Claude uses DOM snapshots to find interactive elements
3. **Intelligent**: Discovers routes dynamically (Vue Router, React Router, Next.js)
4. **Contextual**: Understands the difference between a real bug and an environment issue

This means it works on **any website** without writing test code.

## Examples

```bash
# Test a Vue SPA with login
/test-site https://my-app.com 账号:admin@example.com 密码:123456

# Test specific modules only
/test-site https://my-app.com 账号:user@test.com 密码:pass focus:用户管理,权限设置

# Test without login (public site)
/test-site https://my-public-site.com
```

## License

MIT
