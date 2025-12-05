# 🎃 Kiroween-Hackathon

**Kiroween-Hackathon** is a comprehensive wrapper project containing two production-ready AI-powered application templates that developers can use to rapidly build conversational AI applications with document generation capabilities.

## 📦 What's Inside

This repository contains two complete, production-ready application templates:

### 1. **SecondGuess** - AI Voice SOP Agent
An AI-powered conversational system that generates Standard Operating Procedures (SOPs) through voice-based interaction.

**Use Cases:**
- Process documentation and workflow automation
- Training material generation
- Compliance documentation
- Business process improvement
- Knowledge management systems

### 2. **GTMarket (MarketHero)** - GTM Strategy Generator
An AI-powered Go-To-Market (GTM) strategy generator with a themed UI, demonstrating how to build engaging, branded AI applications.

**Use Cases:**
- Marketing strategy documentation
- Business planning tools
- Sales enablement platforms
- Product launch planning
- Competitive analysis tools

## 🎯 Who Is This For?

This template collection is perfect for:

- **Developers** building AI-powered conversational applications
- **Startups** needing rapid prototyping of document generation systems
- **Enterprises** looking to create internal documentation tools
- **Hackathon participants** who need a solid foundation to build upon
- **AI enthusiasts** learning to integrate Google Gemini and speech services

## 🏗️ Architecture Overview

Both templates share a common architecture pattern:

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend Layer                        │
│  • HTML/CSS/JavaScript UI                               │
│  • Real-time WebSocket communication                    │
│  • Voice input/output interface                         │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                   API Layer (Express)                    │
│  • RESTful endpoints                                    │
│  • JWT authentication                                   │
│  • Rate limiting & security                             │
│  • Request validation                                   │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                  Service Layer                           │
│  • Conversation management                              │
│  • Document generation                                  │
│  • AI integration (Google Gemini)                       │
│  • Speech services (Google Cloud)                       │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                  Export Layer                            │
│  • PDF generation (Puppeteer)                           │
│  • DOCX creation                                        │
│  • Markdown export                                      │
│  • Chart/diagram generation                             │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start Guide

### Prerequisites

Before you begin, ensure you have:

- **Node.js 18+** (LTS recommended)
- **npm 8+** or **yarn 1.22+**
- **Git** for version control
- **Google Cloud Account** (for speech services - optional)
- **Google Gemini API Key** (required for AI features)

### Step 1: Clone the Repository

```bash
git clone https://github.com/mmteles/Kiroween-Hackathon.git
cd Kiroween-Hackathon
```

### Step 2: Choose Your Template

Navigate to the template you want to use:

```bash
# For SOP generation application
cd secondguess

# OR for GTM strategy application
cd GTMarket
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env with your API keys and configuration
nano .env  # or use your preferred editor
```

### Step 5: Start Development Server

```bash
npm run dev
```

Your application will be running at `http://localhost:3000`

## 🔧 Customization Guide

### Creating Your Own Application

Follow these steps to adapt either template for your specific use case:

#### 1. **Define Your Domain**

Identify what type of documents or content your application will generate:
- SOPs, policies, procedures
- Marketing strategies, business plans
- Technical documentation
- Reports, analyses, summaries
- Custom domain-specific content

#### 2. **Customize the Conversation Flow**

**Location:** `src/services/conversation-manager-service.ts`

```typescript
// Modify the conversation prompts and logic
export class ConversationManager {
  // Update system prompts for your domain
  private systemPrompt = `You are an AI assistant specialized in [YOUR DOMAIN]...`;
  
  // Customize conversation stages
  private conversationStages = [
    'introduction',
    'requirements_gathering',
    'detail_collection',
    'validation',
    'finalization'
  ];
}
```

#### 3. **Adapt Document Generation**

**Location:** `src/services/sop-generator-service.ts` (SecondGuess) or equivalent

```typescript
// Customize document structure and templates
export class DocumentGenerator {
  // Define your document sections
  private documentSections = {
    header: this.generateHeader,
    overview: this.generateOverview,
    mainContent: this.generateMainContent,
    appendix: this.generateAppendix
  };
  
  // Modify generation logic for your content type
  async generateDocument(data: any): Promise<Document> {
    // Your custom generation logic
  }
}
```

#### 4. **Update UI and Branding**

**Location:** `public/` directory

```bash
# Update HTML files
public/index.html           # Main interface
public/dashboard.html       # Monitoring dashboard

# Customize CSS
public/halloween-theme.css  # Replace with your theme
# or create
public/your-theme.css

# Replace assets
public/logo.svg            # Your logo
public/favicon.svg         # Your favicon
```

#### 5. **Modify API Endpoints**

**Location:** `src/api/routes/`

```typescript
// Add or modify endpoints for your use case
router.post('/api/your-endpoint', async (req, res) => {
  // Your custom logic
});
```

#### 6. **Configure Export Formats**

**Location:** `src/services/document-exporter-service.ts`

```typescript
// Customize export templates and formats
export class DocumentExporter {
  // Add custom export formats
  async exportAs(format: 'pdf' | 'docx' | 'custom'): Promise<Buffer> {
    switch(format) {
      case 'custom':
        return this.generateCustomFormat();
      // ... other formats
    }
  }
}
```

## 📚 Detailed Template Documentation

### SecondGuess Template

**Best for:** Process documentation, workflow automation, compliance systems

**Key Features:**
- Voice-to-text conversation interface
- Multi-stage conversation management
- Comprehensive SOP generation with templates
- Visual diagram generation (flowcharts, process maps)
- Version control and document refinement
- Multi-format export (PDF, DOCX, Markdown)

**Tech Stack:**
- Backend: Node.js, Express, TypeScript
- AI: Google Gemini
- Speech: Google Cloud Speech-to-Text & Text-to-Speech
- Document: Puppeteer, docx, pdf-lib
- Charts: Mermaid, D3.js, Chart.js
- Testing: Jest, Supertest

**Directory Structure:**
```
secondguess/
├── src/
│   ├── api/              # REST API routes and middleware
│   ├── services/         # Business logic services
│   ├── models/           # TypeScript interfaces and types
│   ├── utils/            # Utilities (logging, config, monitoring)
│   └── index.ts          # Application entry point
├── public/               # Static frontend files
├── dist/                 # Compiled TypeScript output
└── exports/              # Generated document exports
```

**Getting Started:**
```bash
cd secondguess
npm install
cp .env.example .env
# Configure your .env file
npm run dev
```

### GTMarket Template

**Best for:** Marketing tools, strategy generators, branded applications

**Key Features:**
- Themed UI with custom branding (Halloween example)
- GTM strategy generation
- Real-time chat interface
- Voice input with visual feedback
- Analytics dashboard
- Guest authentication
- Netlify/Vercel deployment ready

**Tech Stack:**
- Backend: Node.js, Express, TypeScript
- AI: Google Gemini
- Speech: Google Cloud Speech services
- Frontend: HTML5, CSS3, JavaScript
- Real-time: Socket.IO
- Deployment: Netlify Functions, Vercel

**Directory Structure:**
```
GTMarket/
├── src/
│   ├── api/              # API routes and middleware
│   ├── services/         # Core services
│   ├── ui/               # UI components
│   └── index.ts          # Entry point
├── public/               # Static files with themed UI
├── netlify/functions/    # Serverless functions
└── dist/                 # Build output
```

**Getting Started:**
```bash
cd GTMarket
npm install
cp .env.example .env
# Configure your .env file
npm run dev
```

## 🔑 Environment Configuration

Both templates require similar environment variables:

```bash
# Server Configuration
NODE_ENV=development
PORT=3000
HOST=localhost
API_BASE_URL=http://localhost:3000

# AI Configuration
GEMINI_API_KEY=your_gemini_api_key_here

# Google Cloud (Optional - for speech services)
GOOGLE_APPLICATION_CREDENTIALS=path/to/credentials.json
GOOGLE_CLOUD_PROJECT_ID=your_project_id

# Authentication
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=24h
BCRYPT_ROUNDS=12

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_FORMAT=json
CONSOLE_LOGGING=true
FILE_LOGGING=true

# Document Export
EXPORT_TEMP_DIR=./temp
EXPORT_OUTPUT_DIR=./exports
PDF_TIMEOUT=30000
```

## 🎨 Customization Examples

### Example 1: Legal Document Generator

```typescript
// Adapt SecondGuess for legal documents
class LegalDocumentGenerator extends DocumentGenerator {
  private legalSections = {
    parties: this.generateParties,
    terms: this.generateTerms,
    conditions: this.generateConditions,
    signatures: this.generateSignatures
  };
  
  async generateContract(data: ContractData): Promise<Document> {
    // Custom legal document generation
  }
}
```

### Example 2: Product Requirements Generator

```typescript
// Adapt GTMarket for product requirements
class PRDGenerator extends DocumentGenerator {
  private prdSections = {
    overview: this.generateOverview,
    userStories: this.generateUserStories,
    requirements: this.generateRequirements,
    acceptance: this.generateAcceptanceCriteria
  };
}
```

### Example 3: Custom Branding

```css
/* Replace Halloween theme with your brand */
:root {
  --primary-color: #your-brand-color;
  --secondary-color: #your-secondary-color;
  --accent-color: #your-accent-color;
  --background: #your-background;
  --text-color: #your-text-color;
}

/* Update fonts */
@import url('https://fonts.googleapis.com/css2?family=Your+Font');

body {
  font-family: 'Your Font', sans-serif;
}
```

## 🚀 Deployment Options

### Option 1: Netlify (Recommended for GTMarket)

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
cd GTMarket
netlify deploy --prod
```

### Option 2: Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd secondguess  # or GTMarket
vercel deploy --prod
```

### Option 3: Traditional Hosting (Node.js)

```bash
# Build the application
npm run build

# Start with PM2
pm2 start dist/index.js --name "your-app"

# Or use Docker
docker build -t your-app .
docker run -p 3000:3000 your-app
```

### Option 4: Docker Deployment

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY dist ./dist
COPY public ./public
EXPOSE 3000
CMD ["npm", "start"]
```

## 🧪 Testing

Both templates include comprehensive test suites:

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage

# Run specific test suites
npm test -- --testPathPattern="api"
npm test -- --testPathPattern="services"
```

## 📊 Monitoring and Analytics

Both templates include built-in monitoring:

- **Health Checks:** `/health` endpoint
- **Metrics:** `/metrics` endpoint
- **System Dashboard:** `dashboard.html`
- **API Logs:** `api-dashboard.html`

## 🔒 Security Features

- JWT-based authentication
- Rate limiting per endpoint
- Input validation with Joi
- Helmet.js security headers
- CORS configuration
- Environment variable protection
- SQL injection prevention
- XSS protection

## 🤝 Contributing

We welcome contributions! Here's how to get started:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Write or update tests
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## 📖 Additional Resources

### Documentation Files

**SecondGuess:**
- `QUICK_START.md` - Quick setup guide
- `TESTING_GUIDE.md` - Testing documentation
- `DEPLOYMENT_GUIDE.md` - Deployment instructions
- `TROUBLESHOOTING.md` - Common issues and solutions

**GTMarket:**
- `HALLOWEEN_QUICK_START.md` - Theme setup guide
- `NETLIFY_QUICK_START.md` - Netlify deployment
- `SETUP.md` - Complete setup guide
- `TROUBLESHOOTING.md` - Problem solving

### API Documentation

When running in development mode, API documentation is available at:
- Swagger UI: `http://localhost:3000/api-docs`
- OpenAPI Spec: `http://localhost:3000/api-docs.json`

## 🎯 Use Case Examples

### 1. HR Onboarding System
Use SecondGuess template to create an employee onboarding documentation system.

### 2. Sales Playbook Generator
Adapt GTMarket to generate sales playbooks and strategies.

### 3. Compliance Documentation
Use SecondGuess for regulatory compliance documentation.

### 4. Product Launch Planner
Adapt GTMarket for product launch planning and documentation.

### 5. Training Material Generator
Use either template to create training documentation systems.

## 🐛 Troubleshooting

### Common Issues

**Issue: Server won't start**
```bash
# Check Node version
node --version  # Should be 18+

# Clear and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Issue: API key errors**
```bash
# Verify .env file exists and has correct keys
cat .env | grep API_KEY

# Ensure no trailing spaces or quotes
```

**Issue: Build errors**
```bash
# Clean build
rm -rf dist
npm run build
```

**Issue: Port already in use**
```bash
# Change port in .env
PORT=3001

# Or kill process on port 3000
lsof -ti:3000 | xargs kill -9
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Google Gemini for AI capabilities
- Google Cloud for speech services
- The open-source community for amazing tools and libraries

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/mmteles/Kiroween-Hackathon/issues)
- **Discussions:** [GitHub Discussions](https://github.com/mmteles/Kiroween-Hackathon/discussions)
- **Documentation:** Check the `/docs` directory in each template

---

<div align="center">

**Built with ❤️ for the developer community**

[SecondGuess](./secondguess) • [GTMarket](./GTMarket) • [Documentation](./docs)

</div>
