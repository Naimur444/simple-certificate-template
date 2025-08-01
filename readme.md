# Certificate of Completion Template

A professional, customizable HTML certificate template designed for online learning platforms, training programs, and course completions.

## Features

- **Modern Design**: Clean, professional layout with elegant styling
- **Responsive Layout**: Optimized for both display and print
- **Customizable Elements**: Easy to modify text, colors, and branding
- **Professional Typography**: Uses Google Fonts (Playfair Display & Crimson Text)
- **Visual Elements**: 
  - Gradient backgrounds with subtle patterns
  - Professional corner ornaments
  - QR code placeholder for verification
  - Signature line with instructor details
  - Watermark effect

## Preview
![CERTIFICATE PREVIEW](certificate.png)
The certificate features:
- Purple gradient theme with professional styling
- Center-aligned content layout
- Company logo area (top right)
- Student name with decorative underline
- Course completion description
- Issue date and certificate ID fields
- Instructor signature section
- QR code for verification

## Customization

### Text Fields to Replace

Replace the following placeholder text with actual information:

- `[Student Name]` - Name of the certificate recipient
- `[Course Title]` - Title of the completed course
- `[Issue Date]` - Date when certificate was issued
- `[Certificate ID]` - Unique identifier for the certificate
- `[Instructor Name]` - Name of the course instructor
- `[Instructor Designation]` - Title/position of the instructor
- `Your Company Name` - Replace with your organization's name

### Company Branding

1. **Logo**: Replace the triangle symbol (△) in the `.logo-icon` with your company logo
2. **Company Name**: Update "Your Company Name" with your organization's name
3. **Colors**: Modify the purple gradient theme by changing CSS color variables

### Color Scheme

The template uses a purple gradient theme. Key colors used:
- Primary: `#8B5CF6` (Purple)
- Secondary: `#A855F7`, `#9333EA`, `#7C3AED` (Purple variants)
- Text: `#2D1B69` (Dark purple)
- Accents: `#6D28D9` (Border color)


## File Structure

```
simple-certificate-template/
├── index.html          # Main certificate template
└── README.md          # This documentation
```


## Printing

The certificate is optimized for:
- **Size**: 1000px × 700px (approximately 13.9" × 9.7" at 72 DPI)
- **Orientation**: Landscape
- **Print Quality**: High resolution with print-friendly styling

### Print Settings Recommendation:
- Paper: A4 or Letter (Landscape)
- Margins: Minimum
- Background graphics: Enabled

## Customization Examples

### Changing Colors
```css
/* Replace purple theme with blue */
background: linear-gradient(135deg, #3B82F6 0%, #1D4ED8 30%, #1E40AF 70%, #1E3A8A 100%);
```

### Adding Company Logo
```html
<!-- Replace triangle with image -->
<div class="logo-icon">
    <img src="your-logo.png" alt="Company Logo" style="width: 30px; height: 30px;">
</div>
```

### Custom QR Code
Replace the CSS-generated QR code pattern with an actual QR code image:
```html
<div class="qr-code">
    <img src="qr-code.png" alt="Verification QR Code" style="width: 76px; height: 76px;">
</div>
```

## License

This template is free to use for both personal and commercial projects. Attribution is appreciated but not required.

## Support

For issues or customization requests, please refer to the documentation or modify the CSS/HTML as needed for your specific requirements.