# 🚀 Quick Start Guide

Get your portfolio up and running in 5 minutes!

## What You Have

Your portfolio now includes:
- ✅ Professional HTML structure
- ✅ Modern, responsive CSS styling  
- ✅ Interactive JavaScript functionality
- ✅ SEO optimization
- ✅ Contact form
- ✅ All required sections

## Step-by-Step Setup (5 Minutes)

### 1. Add Your Profile Photo (2 minutes)
- Find a professional headshot photo (clear, well-lit, neutral background)
- Crop it to 800x800 pixels (square)
- Save as `profile.jpg` in the main portfolio folder
- That's it! The website will display it automatically.

### 2. Update Your Contact Info (2 minutes)
Open `index.html` and find these lines:

**Line 391 - Email:**
```html
<a href="mailto:madhav@example.com">madhav@example.com</a>
```
Replace `madhav@example.com` with your actual email

**Line 393 - Phone:**
```html
<a href="tel:+91XXXXXXXXXX">+91 XXXXXXXXXX</a>
```
Replace with your actual phone number

**Lines 176-190 - Social Links:**
Replace the URLs with your actual GitHub, LinkedIn, Twitter profiles

### 3. Add Your Resume (1 minute)
- Create/prepare your resume as a PDF
- Save it as `resume.pdf` in the main portfolio folder
- The download button will work automatically!

### 4. Test It Out!
Open `index.html` in your web browser and test:
- ✅ Navigation menu works
- ✅ Profile photo displays
- ✅ All sections are visible
- ✅ Mobile menu works (click hamburger on narrow window)
- ✅ Links work

**That's it! Your portfolio is now live locally!**

---

## Folder Structure

```
c:/My portfolio/
├── index.html              ← Main file (open this in browser)
├── styles.css              ← Styling (edit for colors)
├── script.js               ← Interactivity (generally don't need to edit)
├── profile.jpg             ← YOUR PHOTO (add this)
├── resume.pdf              ← YOUR RESUME (add this)
├── README.md               ← Full documentation
├── CONFIGURATION.md        ← Detailed setup guide
└── RESUME_CONTENT_GUIDE.md ← Resume tips
```

---

## How to View Locally

**Windows:**
1. Open File Explorer
2. Navigate to `c:\My portfolio\`
3. Double-click `index.html`
4. Website opens in your browser!

**Mac:**
1. Open Finder
2. Navigate to folder
3. Double-click `index.html`
4. Website opens in Safari/Chrome

**Linux:**
1. Open file manager
2. Right-click `index.html`
3. Open with → Browser
4. Enjoy!

---

## Next Steps - Customize Content

### Easy Level (Most Important!)

1. **Edit About Section** (HTML line ~224)
   - Update your background story
   - Include your passion and goals
   - Mention target companies

2. **Edit Skills** (HTML line ~242)
   - Update skill tags to match your abilities
   - Keep them accurate
   - Use industry-standard names

3. **Edit Projects** (HTML line ~313)
   - Update project titles
   - Add real project descriptions
   - Change technologies to what you actually used
   - Add project links (GitHub, demo)

4. **Edit Experience** (HTML line ~395)
   - Update education details
   - Add your timeline items
   - Include relevant achievements

### Medium Level (Nice to Have)

5. **Change Colors** (CSS line ~4)
   - Edit the color variables if you want different look
   - Main color, text color, accent color

6. **Customize Hero Text** (HTML line ~100)
   - Update the role and location if needed
   - Make it personal to you

7. **Update Social Links** (HTML line ~176)
   - Add your actual GitHub URL
   - Add your actual LinkedIn URL
   - Add your email (correct)

### Advanced Level (Optional)

8. **Set Up Email Form** (JavaScript: script.js)
   - Configure FormSubmit or backend service
   - Update email handling

9. **Add Analytics** (HTML head section)
   - Google Analytics tracking
   - Monitor visitor behavior

---

## File Descriptions

### index.html
- Main website file
- Contains all content sections
- Edit this for content changes
- 460+ lines, well-commented

### styles.css  
- All styling and CSS
- Responsive design included
- Color variables at top for easy customization
- Media queries for mobile responsiveness

### script.js
- JavaScript for interactivity
- Mobile menu toggle
- Form validation
- Scroll animations
- Generally don't need to edit

### README.md
- Full documentation about portfolio
- Features, technologies, setup info
- Deployment options

### CONFIGURATION.md
- Detailed customization guide
- Step-by-step content update instructions
- Troubleshooting section

### RESUME_CONTENT_GUIDE.md
- Help with resume content
- Sample text for each section
- ATS optimization tips
- Keywords for target companies

---

## Customization Checklist

Before deploying, update:
- [ ] Profile photo (profile.jpg)
- [ ] Email addresses
- [ ] Phone number
- [ ] GitHub/LinkedIn/Twitter/Portfolio URLs
- [ ] About section with your story
- [ ] Skills to match your experience
- [ ] Project titles and descriptions
- [ ] Experience/timeline items
- [ ] Resume file (resume.pdf)
- [ ] Contact information

---

## View Your Website

Once you have profile.jpg, resume.pdf, and basic info updated:

1. Open `index.html` in your web browser
2. You should see:
   - Hero section with your photo
   - Navigation menu (responsive!)
   - All sections with your content
   - Professional styling

3. Test responsiveness:
   - Resize browser window
   - Navigation becomes hamburger menu
   - Content adjusts to mobile layout
   - Images scale properly

---

## Need Help?

### For Setup Questions
→ See README.md

### For Customization Details
→ See CONFIGURATION.md

### For Content/Resume Help
→ See RESUME_CONTENT_GUIDE.md

### For Specific HTML/CSS Changes
- Each section in index.html is labeled with comments
- CSS variables defined at top of styles.css
- JavaScript functions documented in script.js

---

## Common Questions

**Q: Where do I add my photo?**
A: Save your photo as `profile.jpg` in the main folder (same location as index.html)

**Q: What if I don't have a resume yet?**
A: You can create a simple PDF resume or temporarily disable the download button. See RESUME_CONTENT_GUIDE.md for help.

**Q: How do I change colors?**
A: Edit the color variables in styles.css (top of file). Look for `--primary-color`, `--text-dark`, etc.

**Q: How do I add my actual projects?**
A: Edit the "Projects" section in index.html around line 313. Replace titles, descriptions, and technologies.

**Q: Will this work on mobile?**
A: Yes! The design is fully responsive. Test by resizing your browser window.

**Q: Can I change the fonts?**
A: Yes! Change `font-family` in styles.css around line 27.

**Q: How do I deploy this?**
A: See README.md deployment section. Netlify is recommended (free).

---

## Deployment (When Ready)

When you're happy with your portfolio, deploy it free on:
- **Netlify**: Drag and drop your folder
- **GitHub Pages**: Commit to GitHub, enable Pages
- **Vercel**: Connect GitHub, auto-deploys
- **Any web server**: Upload files via FTP/SFTP

See README.md for detailed deployment instructions.

---

## Quick Reference

| File | Purpose | Edit For |
|------|---------|----------|
| index.html | Website content | Text, sections, projects |
| styles.css | Design & layout | Colors, fonts, spacing |
| script.js | Interactivity | Advanced: form, menu, animations |
| profile.jpg | Your photo | Replace with your image |
| resume.pdf | Resume download | Replace with your resume |

---

**You're all set! Start customizing and make it your own.** 🚀

Questions? Check the appropriate guide file for detailed help!
