# Sonic-5090 Portfolio

A modern, responsive portfolio website for Sonic-5090, showcasing coding projects, drumming passion, and personal interests.

## 🚀 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Project Showcase**: Grid layout for displaying your coding projects
- **Personal Info**: About section highlighting your coding and drumming interests
- **Contact Section**: Easy way for visitors to get in touch
- **Smooth Scrolling**: Navigation with smooth scrolling effects
- **Mobile Navigation**: Hamburger menu for mobile devices

## 📁 File Structure

```
portfolio/
├── index.html      # Main HTML structure
├── styles.css      # CSS styles and animations
├── script.js       # JavaScript for interactivity
└── README.md      # This file
```

## 🛠️ Customization Guide

### 1. Personal Information
Edit `index.html` to update:
- Your name in the logo and hero section
- About section text to reflect your personality
- Contact information (email, social links)

### 2. Projects Section
In `index.html`, find the project cards in the `#projects` section. Each project has commented-out examples showing where to add:

```html
<!-- Link your project here -->
<a href="https://github.com/Sonic-5090/your-project-name" class="btn btn-link" target="_blank">
    <i class="fab fa-github"></i> View on GitHub
</a>
<a href="https://your-demo-link.com" class="btn btn-link" target="_blank">
    <i class="fas fa-external-link-alt"></i> Live Demo
</a>
```

**To add a project:**
1. Copy a project card structure
2. Update the project name, description, and image
3. Uncomment and customize the GitHub/demo links
4. Replace placeholder images with actual project screenshots

### 3. Skills Section
Update the skills in the `.skills-grid` section:
- Add or remove skills as needed
- Customize icons using Font Awesome classes
- Update skill names to match your expertise

### 4. Contact Section
Add your contact links:
- GitHub (already set up)
- Email (update the mailto link)
- Optional: LinkedIn, Twitter, etc.

### 5. Styling Customization
Modify `styles.css` to:
- Change colors in the `:root` section
- Update fonts and spacing
- Adjust animations and transitions

## 🚀 Getting Started

1. **Upload to GitHub Pages**: 
   - Create a new repository named `username.github.io` (where username is your GitHub handle)
   - Upload these files to the repository
   - Enable GitHub Pages in repository settings

2. **Customize Your Content**:
   - Replace placeholder content with your actual information
   - Add your projects with proper descriptions and links
   - Update images with your own screenshots

3. **Test Locally**:
   - Open `index.html` in your browser to test
   - Use browser developer tools to test responsive design

## 📱 Responsive Design

The portfolio is fully responsive and includes:
- Desktop: Full navigation menu, large content areas
- Tablet: Adjusted layout with proper spacing
- Mobile: Hamburger menu, stacked layouts, touch-friendly buttons

## 🎨 Design Features

- **Modern Color Scheme**: Purple/indigo gradient theme
- **Smooth Animations**: Fade-in effects on scroll
- **Interactive Elements**: Hover effects and button ripples
- **Professional Typography**: Clean, readable fonts
- **Icon Integration**: Font Awesome icons throughout

## 🔧 Additional Customizations

### Font Awesome Icons
The template uses Font Awesome for icons. You can add more icons by:
- Adding the Font Awesome CDN link in `index.html` (already included)
- Using icon classes like `<i class="fas fa-code"></i>`

### Custom Images
Replace placeholder images (`https://via.placeholder.com/400x250`) with:
- Your own screenshots
- Photos of you playing drums
- Project mockups

### Additional Sections
You can add more sections by following the existing pattern:
- "Experience" section for work history
- "Blog" section for articles
- "Hobbies" section for drumming and other interests

## 📝 Tips for Success

1. **Keep it Updated**: Regularly add new projects and update your skills
2. **Use High-Quality Images**: Professional screenshots make a better impression
3. **Write Clear Descriptions**: Explain what each project does and what technologies you used
4. **Keep Navigation Simple**: Ensure visitors can easily find what they're looking for
5. **Test on Multiple Devices**: Check how it looks on different screen sizes

## 🌐 Deployment

Once customized, deploy your portfolio by:
1. Pushing the files to your GitHub repository
2. Going to Repository Settings > Pages
3. Selecting the main branch as source
4. Your portfolio will be live at `https://username.github.io`

## 🤝 Contributing

Feel free to fork and customize this template to make it your own! If you find any bugs or have suggestions for improvements, feel free to create an issue or submit a pull request.