# Appalachian Development

A clean, professional website for Appalachian Development—a 501(c)(3) non-profit dedicated to community development, housing rehabilitation, and resource sharing in Proctorville, Ohio and the greater Tri-State area.

## Overview

This site showcases the organization's core initiatives:
- **Housing Rehabilitation** – Welcome Home Ohio (WHO) Grant Program
- **Community Tool & Appliance Library** – Centralized lending facility in Proctorville
- **Mission-Driven Development** – Economic transition and community stability

## Features

- **Responsive Design** – Works seamlessly on desktop, tablet, and mobile
- **Clean Typography** – Professional and readable font hierarchy
- **Contact Form** – Netlify forms integration (submissions go to appalachiandevelopment@gmail.com)
- **Accessible** – Built with semantic HTML
- **Fast Load** – Lightweight static site (no external dependencies)

## Project Structure

```
appalachian-development/
├── index.html         # Main homepage with contact form
├── styles.css         # Professional styling with forest green theme
└── README.md          # This file
```

## Getting Started Locally

### Prerequisites
- A modern web browser
- No build process required

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/developappalachia-hub/Appalachian-Development-.git
   cd Appalachian-Development-
   ```

2. Open locally:
   - **Option A**: Double-click `index.html`
   - **Option B**: Run a local server
     ```bash
     python -m http.server 8000
     # Visit http://localhost:8000
     ```

## Deploying with GitHub Pages

### Step 1: Enable GitHub Pages
1. Go to your repository: **Settings** → **Pages**
2. Under **Source**, select:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
3. Click **Save**

### Step 2: Your Site is Live!
Your site will be available at:
```
https://developappalachia-hub.github.io/Appalachian-Development-/
```

GitHub Pages automatically deploys every time you push to the `main` branch.

## Connecting to Netlify Later

When you're ready to use a custom domain or add advanced features:

### Step 1: Connect Repository to Netlify
1. Go to [netlify.com](https://netlify.com)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** and authorize Netlify
4. Select your **developappalachia-hub/Appalachian-Development-** repository
5. Click **Deploy**

### Step 2: Configure Form Notifications
1. In Netlify dashboard, go to **Site settings** → **Forms**
2. Under **Form notifications**, click **Add notification**
3. Choose **Email notification**
4. Enter your email: `appalachiandevelopment@gmail.com`
5. Save

### Step 3: Connect Your Domain (Optional)
1. Register a domain (GoDaddy, Namecheap, etc.) - typically $10-15/year
2. In Netlify → **Domain settings**
3. Add your custom domain
4. Follow Netlify's DNS instructions

## How Form Submissions Work

The contact form uses Netlify's built-in form handling:
- User fills out and submits the form
- Netlify automatically detects the `netlify` attribute on the `<form>`
- Submission is processed and stored in Netlify dashboard
- Email notification sent to appalachiandevelopment@gmail.com
- No backend server needed!

**Note**: Form submissions only work when deployed on Netlify, not on GitHub Pages alone.

## Customization

### Edit Content
- Update text, mission statements, and program descriptions in `index.html`
- Modify colors by editing CSS values in `styles.css`

### Color Scheme
- **Primary Green**: `#1b4332` (header, footer, buttons)
- **Secondary Charcoal**: `#2d3748` (hero section)
- **Background**: `#f7f9fa` (light gray)
- **Text**: `#333333` (dark gray)

### Add New Sections
Copy the `.card` structure:
```html
<section id="section-name" class="card">
    <h2>Section Title</h2>
    <p>Your content here.</p>
</section>
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **Lightweight**: ~3KB HTML + ~4KB CSS
- **Fast load times** on all connections
- **No external dependencies** required
- **100 Lighthouse Score** potential

## Deployment Timeline

1. ✅ **Now**: Deploy to GitHub Pages (free, instant)
2. 📅 **Later**: Connect to Netlify (add custom domain + working contact form)

## Next Steps

- [ ] Enable GitHub Pages (Settings → Pages)
- [ ] Visit your live site at `https://developappalachia-hub.github.io/Appalachian-Development-/`
- [ ] Share the link!
- [ ] When ready: Connect to Netlify for custom domain
- [ ] Add Google Analytics (optional)
- [ ] Add team member profiles
- [ ] Create blog for updates and news

## Support & Questions

For help with:
- **Site content** – Edit `index.html` directly
- **Styling** – Modify `styles.css`
- **GitHub Pages deployment** – See instructions above
- **Netlify migration** – See Netlify section
- **Form issues** – Only work with Netlify deployment

## License

Open source. Free to modify and deploy.

---

**Contact**: appalachiandevelopment@gmail.com  
**Location**: Proctorville, Ohio  
**Organization**: Appalachian Development (501(c)(3) Non-Profit)

Built to serve the Appalachian region. ❤️
