# Text Template Replacer

A simple JavaScript webapp that allows you to replace placeholders in text templates with custom values.

## Features

- **Template Text Input**: Enter or paste your template text with placeholders
- **Dynamic Replacement**: Replace `COMPANY` and `NAME` placeholders with custom values
- **Modern UI**: Beautiful, responsive design with smooth animations
- **Copy to Clipboard**: One-click copying of the processed text
- **Keyboard Shortcuts**: Use Ctrl/Cmd + Enter to process the text
- **Mobile Friendly**: Responsive design that works on all devices

## How to Use

1. **Open the Application**: Simply open `index.html` in any modern web browser
2. **Enter Template Text**: The default template is pre-filled, or you can enter your own text
3. **Add Replacement Values**: 
   - Enter the company name in the "Company Name" field
   - Enter the person's name in the "Person Name" field
4. **Process the Text**: Click "Replace Placeholders" or press Ctrl/Cmd + Enter
5. **Copy the Result**: Use the "Copy to Clipboard" button to copy the processed text

## Placeholders

The app recognizes these placeholders in your text:
- `COMPANY` - Replaced with the company name you provide
- `NAME` - Replaced with the person's name you provide

## Example

**Input Template:**
```
Hi NAME,

I'm reaching out about a partnership with COMPANY...
```

**With values:**
- Company Name: "Airalo"
- Person Name: "John"

**Result:**
```
Hi John,

I'm reaching out about a partnership with Airalo...
```

## Technical Details

- **Pure JavaScript**: No external dependencies required
- **Modern CSS**: Uses CSS Grid, Flexbox, and modern styling
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Accessibility**: Proper labels, focus states, and keyboard navigation

## Browser Compatibility

Works in all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## Getting Started

1. Download or clone this repository
2. Open `index.html` in your web browser
3. Start using the template replacer!

No server setup or installation required - it's a standalone HTML file that runs entirely in the browser. # outreach-template
