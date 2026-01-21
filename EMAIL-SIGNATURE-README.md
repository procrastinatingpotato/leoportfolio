# Email Signature Setup Guide

This guide will help you set up your professional HTML email signature for Adam Eccles.

## Files Included

1. **email-signature.html** - Full HTML document with complete structure (for preview in browser)
2. **email-signature-optimized.html** - Optimized version ready to copy/paste into email clients

## Quick Start

### Option 1: Gmail

1. Open `email-signature-optimized.html` in a web browser
2. Select all the content between the comment markers (Ctrl+A or Cmd+A)
3. Copy the content (Ctrl+C or Cmd+C)
4. Go to Gmail Settings → See all settings → General → Signature
5. Click "Create new" and give it a name
6. Paste the signature into the editor (Ctrl+V or Cmd+V)
7. Click "Save Changes" at the bottom

### Option 2: Outlook (Desktop)

1. Open `email-signature-optimized.html` in a web browser
2. Select and copy the signature content
3. Open Outlook → File → Options → Mail → Signatures
4. Click "New" to create a new signature
5. Paste the signature into the editor
6. Click "OK" to save

### Option 3: Apple Mail

1. Open `email-signature-optimized.html` in a web browser
2. Select and copy the signature content
3. Open Mail → Preferences → Signatures
4. Click "+" to add a new signature
5. Paste the signature into the editor
6. Uncheck "Always match my default message font"
7. Close the preferences window to save

## Important: Image Hosting

The current signature uses placeholder images. You need to replace these with actual hosted images:

### Images to Replace

1. **Social Media Icons**
   - LinkedIn icon: Currently using `https://cdn-icons-png.flaticon.com/512/174/174857.png`
   - YouTube icon: Currently using `https://cdn-icons-png.flaticon.com/512/174/174883.png`

   **Recommendation**: Host your own versions or use reliable CDN links

2. **Eccles Logo**
   - Replace: `https://via.placeholder.com/150x60/2f5a99/ffffff?text=ECCLES+LOGO`
   - With: Your actual Eccles logo (hosted on ecclesproducts.com or image hosting service)

3. **Certification Logos**
   - Replace the placeholder certification badges:
     - ISO logo: `https://via.placeholder.com/25x25/ffffff/2f5a99?text=ISO`
     - CE logo: `https://via.placeholder.com/25x25/ffffff/2f5a99?text=CE`
     - UKCA logo: `https://via.placeholder.com/25x25/ffffff/2f5a99?text=UK`
   - With: Actual certification badge images

### How to Host Images

**Option 1: Company Website (Recommended)**
Upload images to `https://ecclesproducts.com/email-signature/` and reference them:
```html
<img src="https://ecclesproducts.com/email-signature/eccles-logo.png" alt="Eccles">
```

**Option 2: Image Hosting Services**
- [Imgur](https://imgur.com/) - Free, reliable
- [Cloudinary](https://cloudinary.com/) - Professional, free tier available
- [AWS S3](https://aws.amazon.com/s3/) - Professional, requires setup

**Option 3: Base64 Encoding (Not Recommended)**
- Embeds images directly in HTML
- Increases file size significantly
- May not work in all email clients

## Customization Guide

### Updating Contact Information

Search and replace in the HTML file:

- **Name**: Replace "Adam Eccles" with the new name
- **Title**: Replace "Managing Director" with the new title
- **Phone**: Replace "+44 1922 613 222" and the tel: link
- **Email**: Replace "adam.eccles@ecclesproducts.com" and the mailto: link
- **Social Links**: Update the LinkedIn and YouTube URLs

### Updating Colors

The signature uses these colors:
- **Primary Blue**: `#1a3a6b` (Name, headings)
- **Banner Blue**: `#2f5a99` (Footer background)
- **Text Gray**: `#666666` (Secondary text)
- **White**: `#ffffff` (Banner text)

To change colors, find and replace the hex codes in the HTML.

### Adjusting Size

The signature is designed with `max-width: 650px`. To adjust:
- Change the `max-width` value in the first `<table>` tag
- Consider mobile devices - keep under 600px for best compatibility

## Email Client Compatibility

This signature has been optimized for:
- ✅ Gmail (Web, iOS, Android)
- ✅ Outlook (Desktop, Web, Mobile)
- ✅ Apple Mail (macOS, iOS)
- ✅ Yahoo Mail
- ✅ Thunderbird
- ✅ Most other modern email clients

### Known Limitations

- **Background gradients**: May not display in all email clients (will fall back to solid blue)
- **Border radius**: Rounded corners may not show in older Outlook versions
- **Custom fonts**: Always falls back to Arial/Helvetica for compatibility

## Best Practices

1. **Keep it under 100KB**: Total signature size including images
2. **Test before deploying**: Send test emails to different email clients
3. **Use absolute URLs**: All image sources must be full URLs (https://...)
4. **Optimize images**:
   - Save logos as PNG with transparency
   - Keep image dimensions reasonable (logo ~150px wide)
   - Compress images to reduce file size
5. **Mobile-friendly**: Test on mobile devices - the signature should be readable
6. **Update regularly**: Keep contact information current

## Testing Your Signature

1. Send a test email to yourself
2. Check how it appears in:
   - Desktop email client
   - Webmail
   - Mobile device
3. Test all links (phone, email, social media, website)
4. Verify images load correctly
5. Check formatting in replies and forwards

## Troubleshooting

### Images not showing
- Verify image URLs are publicly accessible
- Check that images are hosted on HTTPS
- Some email clients block external images by default

### Formatting looks broken
- Ensure you copied the entire HTML code
- Try pasting as "Keep source formatting" or similar option
- Some email clients strip certain CSS - this is normal

### Signature too wide on mobile
- The signature should automatically scale
- If not, reduce the max-width to 500px or less

### Links not working
- Verify URLs are complete (include https://)
- Test each link individually
- Update LinkedIn/YouTube URLs to your actual profiles

## Support

For issues or questions about the signature design, contact your web development team.

## Version History

- **v1.0** - Initial HTML email signature creation
  - Table-based layout for maximum compatibility
  - Inline CSS styling
  - Responsive design
  - Placeholder images (to be replaced with actual hosted images)
