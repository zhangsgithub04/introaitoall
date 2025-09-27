# Publishing Guide

This document provides step-by-step instructions for publishing the "Intro to AI" GitBook to various platforms.

## Platform Overview

This GitBook is designed for publication on multiple platforms:

- **GitBook Platform**: Native hosting with advanced features
- **GitHub Pages**: Free web hosting via GitHub
- **Amazon Kindle Direct Publishing (KDP)**: E-book distribution
- **PDF/EPUB/MOBI**: Downloadable formats
- **Custom Website**: Self-hosted options

---

## Publishing to GitBook Platform

### Prerequisites
- GitBook account ([gitbook.com](https://gitbook.com))
- Git repository with your content

### Steps
1. **Create a new Space** in GitBook
2. **Connect GitHub repository**:
   - Go to Space settings
   - Select "GitHub Integration"
   - Authorize and connect your repository
3. **Configure sync**:
   - Set main branch for live version
   - Configure automatic updates
4. **Customize appearance**:
   - Choose theme and colors
   - Add logo and branding
   - Configure navigation

### Benefits
- Professional appearance
- Built-in search and analytics
- Collaborative editing
- Custom domain support
- PDF export functionality

---

## Publishing to GitHub Pages

### Automatic Deployment (Recommended)

The repository includes a GitHub Actions workflow that automatically builds and deploys your GitBook to GitHub Pages.

#### Setup Steps:
1. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Select "GitHub Actions" as source
   
2. **Push to main branch**:
   ```bash
   git add .
   git commit -m "Initial GitBook content"
   git push origin main
   ```

3. **Monitor deployment**:
   - Check Actions tab for build status
   - Site will be available at `https://username.github.io/repository-name`

#### Manual Build Process:
```bash
# Install GitBook CLI
npm install -g gitbook-cli

# Install dependencies
npm install
gitbook install

# Build the book
gitbook build . _book

# Deploy to gh-pages branch
git subtree push --prefix _book origin gh-pages
```

---

## Publishing to Amazon KDP

### Preparing for KDP

1. **Generate EPUB format**:
   ```bash
   gitbook epub . intro-to-ai.epub
   ```

2. **Generate PDF format**:
   ```bash
   gitbook pdf . intro-to-ai.pdf
   ```

### KDP Submission Process

1. **Create KDP account** at [kdp.amazon.com](https://kdp.amazon.com)

2. **Book Details**:
   - Title: "Introduction to Artificial Intelligence"
   - Subtitle: "A Comprehensive Guide to AI Fundamentals"
   - Author: [Your name or institutional affiliation]
   - Description: [Use the description from README.md]
   - Keywords: "artificial intelligence, machine learning, deep learning, AI, computer science, technology"
   - Categories: Computers & Technology > Computer Science

3. **Content Upload**:
   - Upload the EPUB file for Kindle format
   - Upload the PDF for print-on-demand (optional)
   - Review formatting in KDP previewer

4. **Rights and Pricing**:
   - Select territories for distribution
   - Set pricing strategy
   - Choose royalty options

5. **Publish**:
   - Review all details
   - Submit for review (typically 24-72 hours)

### KDP Best Practices

- **Cover Design**: Create a professional cover (tools: Canva, Book Brush)
- **Formatting**: Ensure proper chapter breaks and navigation
- **Metadata**: Use relevant keywords for discoverability
- **Pricing**: Research similar books for competitive pricing
- **Updates**: KDP allows content updates for published books

---

## Custom Website Deployment

### Option 1: Static Site Hosting

**Netlify Deployment**:
```bash
# Build the book
gitbook build

# Deploy to Netlify (install netlify-cli first)
npm install -g netlify-cli
netlify deploy --prod --dir _book
```

**Vercel Deployment**:
```bash
# Build the book
gitbook build

# Deploy to Vercel
npx vercel --prod _book
```

### Option 2: Self-Hosted Solution

**Using Docker**:
```dockerfile
FROM nginx:alpine
COPY _book /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**Deployment**:
```bash
# Build GitBook
gitbook build

# Create Docker image
docker build -t intro-to-ai .

# Run container
docker run -p 80:80 intro-to-ai
```

---

## Format-Specific Builds

### PDF Generation

**Standard PDF**:
```bash
gitbook pdf . intro-to-ai.pdf
```

**High-Quality PDF** (with custom styling):
```bash
# Install calibre for better PDF generation
gitbook pdf . intro-to-ai.pdf --log=debug --debug
```

### EPUB Generation

```bash
gitbook epub . intro-to-ai.epub
```

### MOBI Generation (for older Kindles)

```bash
gitbook mobi . intro-to-ai.mobi
```

---

## Multi-Language Support

### Setting Up Multiple Languages

1. **Create language structure**:
   ```
   ├── en/
   │   ├── README.md
   │   └── SUMMARY.md
   ├── es/
   │   ├── README.md
   │   └── SUMMARY.md
   └── LANGS.md
   ```

2. **Configure LANGS.md**:
   ```markdown
   # Languages
   
   * [English](en/)
   * [Español](es/)
   ```

3. **Build multi-language book**:
   ```bash
   gitbook build
   ```

---

## SEO and Discoverability

### Metadata Optimization

**book.json SEO configuration**:
```json
{
  "title": "Introduction to Artificial Intelligence",
  "description": "A comprehensive guide to AI fundamentals, machine learning, and deep learning",
  "author": "Your Name",
  "variables": {
    "keywords": "artificial intelligence, machine learning, AI, deep learning, neural networks",
    "robots": "index,follow"
  }
}
```

### Content Optimization

- **Clear headings**: Use descriptive H1, H2, H3 tags
- **Internal linking**: Link between related chapters
- **Alt text**: Add descriptions to all images
- **Keywords**: Include relevant terms naturally in content
- **Meta descriptions**: Write compelling chapter summaries

---

## Analytics and Tracking

### Google Analytics Setup

1. **Add tracking to book.json**:
   ```json
   {
     "plugins": ["ga"],
     "pluginsConfig": {
       "ga": {
         "token": "UA-XXXXXXXX-X"
       }
     }
   }
   ```

2. **Install plugin**:
   ```bash
   gitbook install
   ```

### GitBook Analytics

- Built-in analytics in GitBook platform
- Track page views, user engagement
- Export data for further analysis

---

## Maintenance and Updates

### Version Control Strategy

```bash
# Create release branches
git checkout -b release/v1.0
git tag v1.0.0
git push origin v1.0.0

# Update main for new content
git checkout main
# Make updates
git add .
git commit -m "Update Chapter 3 with latest AI developments"
```

### Content Update Workflow

1. **Regular Review Schedule**:
   - Monthly: Check links and references
   - Quarterly: Update examples and case studies
   - Annually: Major content revisions

2. **Community Contributions**:
   - Accept pull requests for improvements
   - Review and incorporate feedback
   - Maintain contributor acknowledgments

3. **Cross-Platform Sync**:
   - Update all publishing platforms when major changes are made
   - Maintain version consistency across platforms

---

## Legal Considerations

### Copyright and Licensing

- **Choose appropriate license**: MIT, Creative Commons, etc.
- **Attribution**: Properly credit all sources and contributors  
- **Third-party content**: Ensure permissions for any external content
- **Educational use**: Consider educational licensing if applicable

### Terms of Service

When publishing on platforms:
- **Amazon KDP**: Review content guidelines and policies
- **GitBook**: Understand commercial use limitations
- **GitHub**: Comply with Terms of Service
- **Self-hosting**: Consider privacy policies and user agreements

---

## Troubleshooting Common Issues

### Build Failures

**Plugin Issues**:
```bash
# Clear plugin cache
rm -rf node_modules
npm install
gitbook install
```

**PDF Generation Problems**:
```bash
# Install required dependencies
npm install -g svgexport
npm install -g calibre
```

### Deployment Issues

**GitHub Pages 404 Errors**:
- Check that `_book` directory is published to `gh-pages` branch
- Verify repository settings for Pages source
- Ensure `index.html` exists in root of published content

**GitBook Sync Issues**:
- Verify webhook configuration
- Check repository permissions
- Review sync logs in GitBook dashboard

---

## Performance Optimization

### Build Optimization

```bash
# Minify assets
gitbook build --timing

# Optimize images before building
# Use tools like imagemin or tinypng
```

### Loading Performance

- **Optimize images**: Compress and resize appropriately
- **Minimize plugins**: Only use necessary plugins
- **CDN usage**: Leverage content delivery networks for assets
- **Caching**: Configure appropriate cache headers

---

*This publishing guide will be updated as new platforms and features become available. For questions or support, refer to the CONTRIBUTING.md file or contact the maintainers.*
