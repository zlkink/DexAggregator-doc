# DexAggregator API Documentation

Welcome to the DexAggregator API documentation! This GitBook documentation provides everything you need to integrate optimal token swaps into your DeFi application.

## 🚀 Quick Links

- **[Getting Started](getting-started/quickstart.md)** - Start integrating in 5 minutes
- **[API Reference](api-reference/README.md)** - Complete API documentation
- **[Integration Guides](integration-guide/README.md)** - Code examples in JavaScript, Python, Go
- **[Swap Types](swap-types/README.md)** - Understanding routing strategies

## 📚 Documentation Structure

```
DexAggregator Docs/
├── Getting Started/
│   ├── Quickstart
│   ├── Core Concepts
│   ├── Supported Chains
│   └── FAQ
│
├── API Reference/
│   ├── Build Route (Auto)
│   ├── Custom Route (Manual)
│   ├── Get Chains
│   ├── Get Contracts
│   ├── Health Check
│   └── Error Codes
│
├── Swap Types/
│   ├── Simple Swap
│   ├── Batch Swap
│   ├── Multi-Hop Swap
│   └── Parallel Multi-Hop
│
├── Integration Guide/
│   ├── JavaScript / TypeScript
│   ├── Python
│   ├── Go
│   ├── Smart Contract Integration
│   ├── Slippage Configuration
│   └── Gas Optimization
│
├── Contracts & Addresses/
│   ├── BSC Mainnet
│   ├── Ethereum Mainnet
│   └── Adding New Chains
│
├── Examples/
│   ├── cURL Examples
│   ├── JavaScript Examples
│   ├── Python Examples
│   └── Go Examples
│
└── Developer Resources/
    ├── Architecture Overview
    ├── Deployment Guide
    ├── Troubleshooting
    └── Contributing
```

## 🎯 What is DexAggregator?

DexAggregator is a Go-based API service that:

- ✅ Integrates KyberSwap's routing algorithm
- ✅ Filters to trusted DEX adapters
- ✅ Generates ready-to-use transaction data
- ✅ Supports 4 swap types: Simple, Batch, Multi-Hop, Parallel Multi-Hop
- ✅ Provides slippage protection
- ✅ Estimates gas costs
- ✅ Supports multiple EVM chains

## 📖 Using This Documentation

### For First-Time Users

1. **[Quickstart Guide](getting-started/quickstart.md)** - Make your first API call
2. **[Core Concepts](getting-started/concepts.md)** - Understand how it works
3. **[JavaScript Integration](integration-guide/javascript.md)** - Full code examples

### For API Developers

1. **[API Reference](api-reference/README.md)** - All endpoints and parameters
2. **[OpenAPI Spec](.gitbook/assets/openapi.yaml)** - Import into Postman/Swagger
3. **[Error Codes](api-reference/error-codes.md)** - Handle errors properly

### For Smart Contract Developers

1. **[Smart Contract Integration](integration-guide/smart-contract.md)** - Call contracts directly
2. **[Contracts & Addresses](contracts/bsc.md)** - Get contract addresses
3. **[Swap Types](swap-types/README.md)** - Understand routing logic

## 🛠️ Deployment

### Using GitBook Cloud (Recommended)

This documentation is designed for GitBook Cloud:

1. **Create a GitBook account** at [gitbook.com](https://www.gitbook.com)
2. **Create a new Space**
3. **Import from GitHub**:
   - Fork/clone this repository
   - Connect GitHub to GitBook
   - Select the repository
   - GitBook auto-deploys on git push
4. **Configure custom domain** (optional)
   - Settings → Domain
   - Add `docs.yourdomain.com`

### Local Preview

```bash
# Install GitBook CLI (legacy, optional)
npm install -g gitbook-cli

# Preview locally
cd dexaggregator-docs
gitbook serve

# Open http://localhost:4000
```

### Self-Hosted Alternatives

If you prefer self-hosting, consider:

- **VitePress**: Modern, Vue-based documentation generator
- **Docusaurus**: React-based, feature-rich
- **MkDocs**: Python-based, simple setup

## 📝 Contributing to Documentation

### File Structure

```
/
├── .gitbook.yaml          # GitBook configuration
├── SUMMARY.md             # Navigation structure
├── README.md              # This file (home page)
│
├── getting-started/       # Beginner guides
├── api-reference/         # API endpoint docs
├── swap-types/            # Swap type explanations
├── integration-guide/     # Integration tutorials
├── contracts/             # Contract addresses
├── examples/              # Code examples
├── developer-resources/   # Advanced topics
│
└── .gitbook/
    └── assets/            # Images, OpenAPI specs
```

### Writing Guidelines

1. **Use GitBook Markdown syntax**:
   ```markdown
   {% hint style="info" %}
   Info box content
   {% endhint %}

   {% file src=".gitbook/assets/file.pdf" %}
   ```

2. **Add front matter** to each page:
   ```markdown
   ---
   description: Page description for SEO
   ---

   # Page Title
   ```

3. **Update SUMMARY.md** when adding new pages:
   ```markdown
   * [New Page](folder/new-page.md)
   ```

4. **Use relative links**:
   ```markdown
   See [API Reference](../api-reference/README.md)
   ```

### Adding New Endpoints

When adding API endpoints:

1. Create Markdown file in `api-reference/`
2. Add to `SUMMARY.md`
3. Update OpenAPI spec in `.gitbook/assets/openapi.yaml`
4. Add examples in `examples/`

### Adding New Integration Guides

1. Create file in `integration-guide/`
2. Follow existing structure:
   - Prerequisites
   - Setup
   - Basic Example
   - Advanced Features
   - Error Handling
3. Add code examples in multiple languages
4. Link to API Reference

## 🎨 Styling & Customization

### GitBook Customization

In GitBook web UI:

- **Appearance** → Choose light/dark theme colors
- **Logo** → Upload your logo
- **Favicon** → Custom favicon
- **Custom CSS** → Add custom styles

### Markdown Features

GitBook supports:

- ✅ GitHub Flavored Markdown
- ✅ Syntax highlighting
- ✅ Tables
- ✅ Hint boxes
- ✅ File embeds
- ✅ OpenAPI integration
- ✅ Tabs (for multi-language examples)

Example with tabs:

```markdown
{% tabs %}
{% tab title="JavaScript" %}
const result = await fetch('/api/route/build');
{% endtab %}

{% tab title="Python" %}
result = requests.post('/api/route/build')
{% endtab %}
{% endtabs %}
```

## 🔗 Links & Resources

### Official Resources

- **GitHub Repository**: [DexAggregator-go-server](https://github.com/YourOrg/DexAggregator-go-server)
- **Smart Contracts**: [DexAggregator-contracts](https://github.com/YourOrg/DexAggregator-contracts)
- **API Base URL**: `https://api.yourdomain.com`

### Related Documentation

- [KyberSwap Docs](https://docs.kyberswap.com/)
- [Ethers.js Docs](https://docs.ethers.org/)
- [GitBook Docs](https://docs.gitbook.com/)

## 📞 Support

- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/YourOrg/DexAggregator-go-server/issues)
- 💬 **Community**: [Discord](#) / [Telegram](#)
- 📧 **Email**: support@yourdomain.com

## 📄 License

This documentation is open source under [MIT License](https://opensource.org/licenses/MIT).

---

**Ready to get started?** → [Quickstart Guide](getting-started/quickstart.md)

**Need API reference?** → [API Documentation](api-reference/README.md)

**Want code examples?** → [Integration Guides](integration-guide/README.md)
