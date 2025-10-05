# Air Charters Legal Documentation

This repository contains the legal documentation for the Air Charters mobile application, hosted on GitHub Pages.

## 📁 Structure

```
air-charters-docs/
├── index.html              # Main landing page
├── delete-account.html     # Account deletion instructions
├── privacy-policy.html     # Privacy policy
├── terms-of-service.html   # Terms of service
├── cookie-policy.html      # Cookie policy
├── assets/
│   ├── css/
│   │   └── style.css       # Shared styles
│   ├── js/                 # JavaScript files (if needed)
│   └── images/
│       └── logo.png        # Company logo
└── README.md               # This file
```

## 🚀 GitHub Pages Setup

### 1. Create GitHub Repository
1. Go to [GitHub](https://github.com) and create a new repository
2. Name it `air-charters-docs` (or your preferred name)
3. Make it public (required for free GitHub Pages)

### 2. Upload Files
1. Upload all files from this folder to your repository
2. Add a logo image to `assets/images/logo.png`
3. Commit and push the files

### 3. Enable GitHub Pages
1. Go to your repository settings
2. Scroll down to "Pages" section
3. Under "Source", select "Deploy from a branch"
4. Choose "main" branch and "/ (root)" folder
5. Click "Save"

### 4. Access Your Site
Your site will be available at:
```
https://[your-username].github.io/air-charters-docs/
```

## 🔧 Customization

### Update URLs
Replace `[your-username]` with your actual GitHub username in:
- `delete-account.html` (line with GitHub Pages URL)
- Any other references to the site URL

### Add Logo
1. Add your company logo to `assets/images/logo.png`
2. Recommended size: 56x56 pixels
3. Supported formats: PNG, JPG, SVG

### Update Contact Information
Update the following in all HTML files:
- Email addresses
- Company name
- Business address
- Phone numbers

### Customize Styling
Edit `assets/css/style.css` to match your brand:
- Colors (CSS variables at the top)
- Fonts
- Spacing and layout
- Brand-specific styling

## 📱 Mobile App Integration

### Google Play Store
Use these URLs in your app store listing:
- **Privacy Policy**: `https://[your-username].github.io/air-charters-docs/privacy-policy.html`
- **Terms of Service**: `https://[your-username].github.io/air-charters-docs/terms-of-service.html`
- **Delete Account**: `https://[your-username].github.io/air-charters-docs/delete-account.html`

### App Store (iOS)
Use the same URLs in your iOS app store listing.

### In-App Links
Link to these pages from your mobile app:
```dart
// Example Flutter code
launchUrl(Uri.parse('https://[your-username].github.io/air-charters-docs/privacy-policy.html'));
```

## 🔄 Updates

### Making Changes
1. Edit the HTML files locally
2. Test the changes
3. Commit and push to GitHub
4. Changes will be live within a few minutes

### Version Control
- Keep track of changes in git
- Use meaningful commit messages
- Consider using branches for major updates

## 📋 Checklist

- [ ] Create GitHub repository
- [ ] Upload all files
- [ ] Add company logo
- [ ] Update contact information
- [ ] Replace placeholder URLs
- [ ] Enable GitHub Pages
- [ ] Test all pages
- [ ] Update app store listings
- [ ] Test mobile app integration

## 🆘 Support

If you need help with:
- GitHub Pages setup
- Customizing the design
- Adding new pages
- Mobile app integration

Contact: [your-support-email]

## 📄 License

This documentation is for Air Charters Ltd. All rights reserved.
