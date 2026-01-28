# Anandita Narayan - Portfolio Website

A professional portfolio website with violet, grey, and white theme showcasing my experience as a Product Manager specializing in Insurance, Payments, and Platform Products.

## 🎨 Design Theme

- **Primary Color**: Violet (#7C3AED)
- **Secondary Color**: Light Violet (#A78BFA)
- **Accent Color**: Pale Violet (#DDD6FE)
- **Text**: Dark Grey (#1F2937) & Medium Grey (#6B7280)
- **Background**: White & Light Grey (#F9FAFB)

## ✨ Features

- **Responsive Design** - Works beautifully on all devices
- **Smooth Animations** - Engaging scroll animations and transitions
- **Interactive Elements** - Hover effects, skill bars, and dynamic counters
- **Section-by-Section Layout** - Clean, organized presentation
- **SEO Optimized** - Proper meta tags and semantic HTML

## 📁 Project Structure

```
portfolio-website/
│
├── index.html              # Main HTML file
├── styles.css              # All styling and animations
├── script.js               # Interactive functionality
├── Anandita_Narayan.pdf    # Resume file
└── README.md               # This file
```

## 🚀 Deployment to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to GitHub and create a new repository named: `andynoob29.github.io`
   - **Important**: The repository name MUST be `your-username.github.io`
2. Make it public
3. Don't initialize with README (we already have one)

### Step 2: Push Your Code

```bash
# Navigate to your portfolio directory
cd portfolio-website

# Initialize Git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Portfolio website with violet theme"

# Add your GitHub repository as remote
git remote add origin https://github.com/andynoob29/andynoob29.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Access Your Website

After a few minutes, your website will be live at:
**https://andynoob29.github.io**

## 📱 Sections

1. **Home** - Hero section with introduction and floating violet cards
2. **About** - Background and key achievements with stats
3. **Experience** - Work history timeline
4. **Projects** - Project showcase and achievements
5. **Skills** - Technical and soft skills with animated progress bars
6. **Education** - Academic background
7. **Contact** - Ways to get in touch + download resume

## 🔧 Customization

### Adding Your Photo

Replace the placeholder in the About section:
1. Add your photo file to the project folder (e.g., `photo.jpg`)
2. Update the CSS for `.image-placeholder` in `styles.css`:

```css
.image-placeholder {
    background-image: url('photo.jpg');
    background-size: cover;
    background-position: center;
}

.image-placeholder::before {
    display: none;
}
```

### Changing Colors

Update the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #7C3AED;    /* Your violet */
    --secondary-color: #A78BFA;  /* Light violet */
    --accent-color: #DDD6FE;     /* Pale violet */
}
```

### Updating Content

All content is in `index.html` - simply edit the text, links, and information as needed.

## 🛠️ Technologies Used

- HTML5
- CSS3 (with CSS Variables and Animations)
- Vanilla JavaScript
- Google Fonts (Playfair Display, DM Sans)

## 📈 Performance

- Fully responsive design
- Optimized animations using CSS transforms
- Lazy loading for animations
- Smooth scroll performance
- No external dependencies

## 🤝 Connect

- **Email**: p22anandita@iimnagpur.ac.in
- **LinkedIn**: [Your LinkedIn Profile]
- **GitHub**: [@andynoob29](https://github.com/andynoob29)
- **Phone**: +91-9003738369

## 📄 License

This portfolio website is created by Anandita Narayan. Feel free to use this as inspiration for your own portfolio!

---

**Built with 💜 and lots of ☕**
