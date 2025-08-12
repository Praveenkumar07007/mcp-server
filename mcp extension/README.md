A VS Code extension demonstrating Model Context Protocol (MCP) integration for AI-powered test generation using Playwright.

## 🚀 Quick Start

### Prerequisites
- Node.js (Latest LTS)
- VS Code

### Setup & Run
```bash
# Install dependencies
npm install

# Run the extension
# Press F5 in VS Code or use Run and Debug → "Run Extension"
```

## 🧪 How to Test

### 1. Run Playwright Tests
```bash
npm test                    # Run all tests
npm run test:headed        # Run with visible browser
```

### 2. Generate AI Tests
1. Open VS Code Chat (`Ctrl+Shift+I`)
2. Add `.github/generate_tests.prompt.md` to context
3. Type: "Explore https://debs-obrien.github.io/playwright-movies-app"
4. Watch AI generate tests automatically!

## 📁 Key Files

```
mcp-extension-sample/
├── src/extension.ts        # Main extension code
├── tests/                  # Playwright tests
├── .vscode/
│   ├── mcp.json           # MCP server config
│   └── settings.json      # Auto-approve tools
└── .github/
    └── generate_tests.prompt.md  # AI prompt
```

## 🎯 What This Demo Shows

- **MCP Integration**: Connect external tools to VS Code
- **AI Test Generation**: Autonomous test creation via browser exploration
- **Playwright Automation**: Real browser testing with AI guidance

## 🛠️ Commands

```bash
npm run compile     # Build TypeScript
npm run watch      # Auto-compile on changes
npm test           # Run Playwright tests
```

## ✅ Success Indicators

- Extension loads without errors
- Can add/remove MCP servers via commands
- Tests pass: `2 passed (28.8s)`
- AI agent can explore websites and generate tests

## 📚 Learn More

- [Model Context Protocol](https://spec.modelcontextprotocol.io/)
- [Playwright Documentation](https://playwright.dev/)
- [VS Code Extension API](https://code.visualstudio.com/api)
