# Conversight AI API Documentation

This repository contains the complete Mintlify documentation for the Conversight AI Loan Analytics API.

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm
- Mintlify CLI

### Installation

1. Install Mintlify CLI:
```bash
npm i -g mintlify
```

2. Navigate to the documentation directory:
```bash
cd /Users/praveen/Documents/conversight_api
```

3. Start the development server:
```bash
mintlify dev
```

4. Open your browser to `http://localhost:3000`

## 📁 Documentation Structure

```
conversight_api/
├── mint.json                 # Mintlify configuration
├── openapi.yaml             # OpenAPI specification
├── introduction.mdx         # Main introduction page
├── quickstart.mdx           # Getting started guide
├── authentication.mdx       # Auth documentation
├── concepts/                # Core concepts
│   ├── use-cases.mdx       # Use case explanations
│   ├── metrics.mdx         # Metrics and scoring
│   ├── pagination.mdx      # Pagination guide
│   └── rate-limits.mdx     # Rate limiting
├── guides/                  # Integration guides
│   └── webhook-setup.mdx   # Webhook implementation
├── api-reference/          # API endpoint documentation
│   ├── dashboard/          # Dashboard endpoints
│   ├── agents/             # Agent management
│   ├── users/              # User management
│   ├── collections/        # Collections analytics
│   ├── pre-sales/          # Pre-sales analytics
│   ├── post-sales/         # Post-sales analytics
│   ├── analytics/          # Cross-platform analytics
│   ├── webhooks/           # Webhook endpoints
│   └── auth/               # Authentication
└── resources/              # Reference materials
    ├── errors.mdx          # Error handling guide
    ├── glossary.mdx        # Terms and definitions
    └── changelog.mdx       # Version history
```

## 🛠 Customization

### Branding

Update the following in `mint.json`:

```json
{
  "name": "Your API Name",
  "logo": {
    "dark": "/logo/dark.svg",
    "light": "/logo/light.svg"
  },
  "colors": {
    "primary": "#0D9488",
    "light": "#07C3F2", 
    "dark": "#0D9488"
  }
}
```

### Navigation

Modify the `navigation` array in `mint.json` to add, remove, or reorganize sections.

### Content

- Edit `.mdx` files to update content
- Add new pages by creating `.mdx` files and referencing them in navigation
- Update the OpenAPI spec in `openapi.yaml` for API reference generation

## 📝 Content Guidelines

### Writing Style

- Use clear, concise language
- Include practical examples
- Provide context for business users
- Add troubleshooting tips where relevant

### Code Examples

- Include multiple programming languages (JavaScript, Python, PHP, cURL)
- Use realistic data in examples
- Show both request and response examples
- Include error handling patterns

### API Documentation

- Document all parameters (required/optional)
- Include response schemas
- Provide example payloads
- Explain error conditions

## 🚀 Deployment

### Mintlify Cloud

1. Connect your repository to Mintlify
2. Configure your custom domain (optional)
3. Deploy automatically on git push

### Self-Hosted

1. Build the static site:
```bash
mintlify build
```

2. Deploy the `out/` directory to your hosting provider

## 📊 Analytics

Track documentation usage by adding analytics to `mint.json`:

```json
{
  "analytics": {
    "gtag": {
      "measurementId": "G-XXXXXXXXXX"
    }
  }
}
```

## 🔧 Development

### Adding New Endpoints

1. Update `openapi.yaml` with the new endpoint specification
2. Create corresponding `.mdx` file in `api-reference/`
3. Add to navigation in `mint.json`
4. Include usage examples and error cases

### Adding New Guides

1. Create `.mdx` file in appropriate directory
2. Add to navigation structure
3. Include step-by-step instructions
4. Provide code examples

### Testing

- Test all code examples
- Verify internal links work
- Check responsive design
- Validate OpenAPI specification

## 📞 Support

- **Documentation Issues**: Create GitHub issue
- **API Questions**: support@conversight-ai.com
- **Feature Requests**: features@conversight-ai.com

## 📄 License

This documentation is proprietary to Conversight AI. See license terms in your service agreement.
