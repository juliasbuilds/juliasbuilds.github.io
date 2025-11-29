# Julius Builds - Construction & Renovation Website

A modern, responsive website for Julius Builds, featuring Trinidad and Tobago flag colors (Red #CE1126, Black #000000, White #FFFFFF).

## Features

- ✅ **Responsive Design** - Works perfectly on all devices
- ✅ **Hero Slider** - Auto-playing image slider with navigation
- ✅ **Cost Calculator** - Interactive tool to estimate project costs
- ✅ **Filterable Gallery** - Isotope-like filtering for project showcase
- ✅ **Lightbox Gallery** - Full-screen image viewing
- ✅ **AJAX Contact Form** - Seamless form submission
- ✅ **Google Maps Integration** - With Snazzy Maps dark theme styling
- ✅ **Sticky Navigation** - Always accessible menu
- ✅ **Smooth Scrolling** - Enhanced user experience
- ✅ **Animated Stats** - Counter animations on scroll

## Project Structure

```
juliusBuilds/
├── index.html          # Homepage
├── about.html          # About page
├── services.html       # Services page
├── gallery.html        # Gallery with filters
├── contact.html        # Contact form & calculator
├── css/
│   └── style.css       # Main stylesheet
├── js/
│   └── main.js         # All JavaScript functionality
└── README.md           # This file
```

## Setup Instructions

### 1. Google Maps API Key

To enable the map on the contact page, you'll need to:

1. Get a Google Maps API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Enable the "Maps JavaScript API"
3. Replace `YOUR_API_KEY` in `contact.html` (line 186) with your actual API key:

```html
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap" async defer></script>
```

### 2. Contact Form Backend

The contact form currently uses a simulated AJAX request. To make it functional:

1. Update the `contactForm` event listener in `js/main.js` (around line 300)
2. Replace the simulated timeout with an actual API call:

```javascript
fetch('/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(result => {
    showFormMessage('success', 'Thank you! Your message has been sent successfully.');
    contactForm.reset();
})
.catch(error => {
    showFormMessage('error', 'Sorry, there was an error sending your message. Please try again.');
});
```

### 3. Running Locally

Simply open `index.html` in a web browser, or use a local server:

**Using Python:**
```bash
python -m http.server 8000
```

**Using Node.js (http-server):**
```bash
npx http-server
```

Then visit `http://localhost:8000`

## Customization

### Colors

The site uses Trinidad and Tobago flag colors defined in CSS variables:

```css
--color-red: #CE1126;
--color-black: #000000;
--color-white: #FFFFFF;
```

To change colors, update these variables in `css/style.css`.

### Content

- Update company information in all HTML files
- Replace placeholder images (currently using Unsplash URLs)
- Update contact information in footer and contact page
- Modify service descriptions and pricing in the calculator

### Cost Calculator Pricing

Edit the `pricing` object in `js/main.js` (around line 200) to adjust base prices per square foot for different project types and complexity levels.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Notes

- Images are currently using Unsplash placeholder URLs - replace with your own project photos
- Phone number and email are placeholders - update with actual contact information
- Social media links are placeholders - add your actual social media URLs
- The map location is set to Port of Spain, Trinidad - update coordinates in `js/main.js` if needed

## License

This project is created for Julius Builds. All rights reserved.

