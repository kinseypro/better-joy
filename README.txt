================================================================================
                    BETTERJOY WEBSITE - README
================================================================================

Welcome to the BetterJoy Website!

This is a professional, modern, responsive multi-page website built with HTML, 
CSS, and JavaScript. The website is designed to showcase the BetterJoy 
application that allows users to connect Nintendo Switch Joy-Con controllers 
to their Windows PC.

================================================================================
                         FILE STRUCTURE
================================================================================

BetterJoy/
│
├── index.html          - Home page with hero section and content
├── about.html          - About page with mission and vision
├── contact.html        - Contact page with Google Form integration
├── download.html       - Download page with prominent download button
├── style.css           - All styling and responsive design
├── script.js           - Interactive features and animations
└── README.txt          - This file (setup and customization guide)

================================================================================
                    HOW TO RUN THE SITE LOCALLY
================================================================================

1. BASIC SETUP:
   - Extract all files to a folder on your computer
   - Make sure all files are in the same directory
   - No installation or server setup required!

2. OPEN THE WEBSITE:
   - Double-click on "index.html" to open in your default browser
   - OR right-click on "index.html" → "Open with" → Choose your browser

3. NAVIGATE THE SITE:
   - Use the navigation bar to visit different pages
   - All pages are fully functional locally
   - External links will open in new tabs

4. TESTING RESPONSIVE DESIGN:
   - Press F12 in your browser to open Developer Tools
   - Click the device toolbar icon (or press Ctrl+Shift+M)
   - Test different screen sizes (mobile, tablet, desktop)

================================================================================
                    HOW TO CUSTOMIZE THE WEBSITE
================================================================================

1. CHANGING COLORS:
   
   Open "style.css" and find the CSS Variables section at the top:
   
   :root {
       --primary-color: #558EFF;      /* Main brand color (blue) */
       --secondary-color: #1D2125;    /* Dark text/footer color */
       --bg-light: #F8F8F8;           /* Light background */
       --bg-white: #FFFFFF;           /* White background */
       --text-dark: #1D2125;          /* Main text color */
       --text-gray: #5E6C84;          /* Secondary text color */
       --text-light: #8993A4;         /* Light text color */
   }
   
   Simply replace the hex color codes with your preferred colors.

2. REPLACING GOOGLE FORM LINK:
   
   Open "contact.html" and search for this line:
   
   <a href="https://docs.google.com/forms/d/e/1FAIpQLSd..." 
   
   Replace the URL with your own Google Form link.

3. CHANGING GITHUB REPOSITORY LINK:
   
   Search and replace all instances of:
   "https://github.com/kinseypro/BetterJoy"
   
   With your own GitHub repository URL.
   
   Files to update:
   - index.html
   - about.html
   - contact.html
   - download.html

4. UPDATING DOWNLOAD LINK:
   
   Open "download.html" and search for:
   "https://betterjoy.net/download-for-windows/"
   
   Replace with your actual download link.

5. CHANGING OFFICIAL SITE LINK:
   
   Search and replace:
   "https://betterjoy.net/"
   
   With your official website URL (if different).

6. MODIFYING FOCUS KEYWORDS AND LINKS:
   
   Open "index.html" and search for these keywords:
   - "betterjoy"
   - "connect nintendo switch joy cons with betterjoy"
   - "ryujinx motion controls"
   
   Update the href attributes and text as needed.

7. CHANGING TEXT CONTENT:
   
   - Open any HTML file in a text editor
   - Find the section you want to modify
   - Edit the text between HTML tags
   - Save and refresh your browser

8. ADDING/REMOVING SECTIONS:
   
   - Each major section has a <section> tag with a class
   - Copy an entire <section>...</section> block to duplicate it
   - Delete a section block to remove it
   - Update IDs and classes as needed

9. CUSTOMIZING FONTS:
   
   Current fonts: Inter and Poppins (from Google Fonts)
   
   To change fonts:
   - Open each HTML file
   - Find the Google Fonts link in the <head> section
   - Replace with your preferred font link from fonts.google.com
   - Update font-family in style.css

10. MODIFYING NAVIGATION:
    
    Open all HTML files and find the <nav> section.
    Add or remove <li> items in the <ul class="nav-menu"> section.

================================================================================
                    RESPONSIVE BREAKPOINTS
================================================================================

The website is responsive and adapts to different screen sizes:

- Desktop:       992px and above
- Tablet:        768px - 991px
- Mobile:        Below 768px
- Small Mobile:  Below 480px

To modify breakpoints, edit the @media queries at the bottom of style.css.

================================================================================
                    KEY FEATURES INCLUDED
================================================================================

✓ Fully responsive design (mobile, tablet, desktop)
✓ Modern, clean UI with smooth animations
✓ Mobile-friendly navigation menu with toggle
✓ SEO-optimized with semantic HTML
✓ Fast loading with optimized CSS
✓ Cross-browser compatible
✓ Smooth scrolling and hover effects
✓ Professional color scheme
✓ Google Forms integration
✓ External link handling
✓ Animated elements on scroll
✓ Button ripple effects

================================================================================
                    BROWSER COMPATIBILITY
================================================================================

The website is tested and compatible with:

✓ Google Chrome (latest)
✓ Mozilla Firefox (latest)
✓ Microsoft Edge (latest)
✓ Safari (latest)
✓ Opera (latest)

Minimum browser versions:
- Chrome 80+
- Firefox 75+
- Edge 80+
- Safari 13+

================================================================================
                    DEPLOYMENT OPTIONS
================================================================================

1. GITHUB PAGES:
   - Create a GitHub repository
   - Upload all files to the repository
   - Go to Settings → Pages
   - Select main branch and save
   - Your site will be live at: username.github.io/repo-name

2. NETLIFY:
   - Create a free account at netlify.com
   - Drag and drop your folder
   - Your site will be live instantly with a free subdomain

3. VERCEL:
   - Create a free account at vercel.com
   - Import your GitHub repository or upload files
   - Automatic deployment with free hosting

4. TRADITIONAL WEB HOSTING:
   - Upload all files to your hosting via FTP
   - Access your site at your domain

================================================================================
                    SEO OPTIMIZATION TIPS
================================================================================

1. Update meta descriptions in each HTML file:
   <meta name="description" content="Your description here">

2. Add your keywords naturally in content (already done)

3. Use proper heading hierarchy (H1 → H2 → H3)

4. Ensure all images have alt text (add when you add real images)

5. Create a sitemap.xml file for search engines

6. Submit your site to Google Search Console

================================================================================
                    TROUBLESHOOTING
================================================================================

PROBLEM: Styles not loading
SOLUTION: Ensure style.css is in the same folder as HTML files

PROBLEM: JavaScript not working
SOLUTION: Ensure script.js is in the same folder and check browser console

PROBLEM: Navigation menu stuck open on mobile
SOLUTION: Refresh the page or click outside the menu

PROBLEM: External links not opening
SOLUTION: Check your internet connection and link URLs

PROBLEM: Fonts not loading
SOLUTION: Check your internet connection (Google Fonts requires internet)

================================================================================
                    ADDITIONAL CUSTOMIZATION
================================================================================

ADDING SOCIAL MEDIA LINKS:
- Open the HTML files
- Find the footer section
- Add new social links following the existing pattern

CHANGING FOOTER TEXT:
- Find <div class="footer-bottom"> in each HTML file
- Update copyright year and credit text

ADDING NEW PAGES:
- Duplicate an existing HTML file
- Rename it (e.g., features.html)
- Update the content
- Add a link to it in the navigation menu

MODIFYING BUTTON STYLES:
- Open style.css
- Find the "Buttons" section
- Adjust padding, font-size, border-radius, etc.

================================================================================
                    SUPPORT & CREDITS
================================================================================

This website was designed and developed with modern web standards using:
- HTML5 for semantic structure
- CSS3 for styling and animations
- Vanilla JavaScript for interactivity
- Google Fonts (Inter and Poppins)

Design inspired by: https://betterjoy.net/
Color Palette: #F8F8F8, #FFFFFF, #558EFF, #1D2125

For questions or support:
- Check the HTML comments in the code
- Refer to MDN Web Docs (developer.mozilla.org)
- Search for specific CSS/JavaScript tutorials online

================================================================================
                    CREDITS & LICENSE
================================================================================

Website designed and developed for BetterJoy project.
Designed & Developed with ❤️

Feel free to modify and customize this website to fit your needs!

================================================================================
                         END OF README
================================================================================
