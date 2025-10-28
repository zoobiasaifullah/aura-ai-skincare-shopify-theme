# Aura AI Skincare - Image & Icon Guide

## 🎨 Icons & Visual Elements

The theme now includes comprehensive icon and image support across all sections.

### ✅ What's Already Included

#### Font Awesome Icons
All sections use Font Awesome 6.4.0 icons, loaded automatically from CDN.

**Current Icon Usage:**
- **Hero Section**: Camera icon for AI Analysis button, Play icon for Learn More
- **Value Props**: Custom gradient icon badges (customizable per card)
- **Services**: Product icons with gradient backgrounds, Check marks for features
- **Reviews**: Star ratings (animated), Customer avatars with fallback initials
- **FAQ**: Question mark with rotate animation on expand
- **Navigation**: Shopping cart icon with item count badge

#### Custom SVG Icons
Located in `assets/aura-icons.svg`:
- Skincare bottle
- Microscope (AI/Science)
- Leaf (Natural)
- Sparkle (Clean/Pure)
- Droplet (Hydration)
- Heart (Care)
- Shield with check (Protection)
- Star (Quality)
- Camera (Analysis)
- Chart (Results)
- Quiz

---

## 📸 Adding Images Through Shopify Admin

### Hero Section Image
1. Go to **Online Store > Themes > Customize**
2. Click on the **Hero Section**
3. In the section settings, find **"Hero Image"**
4. Click **"Select image"**
5. Upload an image (recommended: 800x800px or 1200x600px)
6. Set the alt text: "AI Skincare Analysis"
7. Enable **"Show Badge on Image"** for the floating rating badge
8. Customize badge text and value (default: "Customer Rating 4.9/5")

**Recommended Images:**
- Person using phone for skin analysis
- Clean skincare products arranged aesthetically
- Close-up of healthy, glowing skin
- AI/Technology themed abstract visual

### Service Card Images
1. In the theme editor, navigate to **Services Section**
2. Click on a service block (AI Analysis, Quiz, or Routine)
3. Find the **"Image"** setting
4. Upload product/service images (recommended: 800x600px)
5. Set appropriate alt text

**If no image is uploaded:**
- Automatic gradient placeholder appears
- Shows the service icon in a circular gradient badge
- Displays service title below icon
- Matches Aura color scheme

**Image Ideas:**
- **AI Skin Analysis**: Phone camera scanning face, dermatology technology
- **Smart Quiz**: Questionnaire interface, person thinking
- **Minimalist Routine**: Clean product bottles, organized skincare

### Review Customer Photos
1. Navigate to **Reviews Section** in the editor
2. Click on a review block
3. Find **"Customer Photo"** setting
4. Upload optional customer photo (recommended: 100x100px square)
5. Leave empty to show gradient initial badge

**If no photo:**
- Shows first letter of customer name
- Gradient background (lavender to rose)
- Professional fallback appearance

---

## 🎯 Image Specifications

### Recommended Sizes

| Section | Image Type | Dimensions | Format |
|---------|-----------|------------|--------|
| Hero | Feature Image | 1200x600px | JPG/PNG |
| Services | Product Card | 800x600px | JPG/PNG |
| Reviews | Customer Avatar | 100x100px | JPG/PNG |
| Logo | Navigation Logo | 120x60px | PNG |

### Optimization Tips
- Use WebP format for faster loading (Shopify auto-converts)
- Keep file sizes under 200KB
- Use descriptive file names (ai-skin-analysis.jpg)
- Always add alt text for accessibility

---

## 🎨 Icon Customization

### Value Props Icons
Each value proposition card can use any Font Awesome icon:

**Available in settings:**
- Icon name (e.g., `fa-microscope`, `fa-leaf`, `fa-heart`)
- Icon color scheme: `lavender`, `rose`, or `mint`

**Recommended Combinations:**

**Science/Technology Theme:**
- 💜 Lavender + `fa-microscope` - AI Analysis, Science-backed
- 💜 Lavender + `fa-brain` - Smart Technology, Intelligence
- 💜 Lavender + `fa-atom` - Scientific Formula, Innovation
- 💜 Lavender + `fa-flask` - Lab-tested, Research

**Natural/Wellness Theme:**
- 💚 Mint + `fa-leaf` - Natural Ingredients, Organic
- 💚 Mint + `fa-seedling` - Growth, Natural Beauty
- 💚 Mint + `fa-spa` - Wellness, Self-care
- 💚 Mint + `fa-droplet` - Hydration, Moisture

**Care/Quality Theme:**
- 💗 Rose + `fa-heart` - Care, Compassion, Wellness
- 💗 Rose + `fa-star` - Premium Quality, Excellence
- 💗 Rose + `fa-shield-halved` - Protection, Safety
- 💗 Rose + `fa-hand-holding-heart` - Personal Care

**Current Default Setup:**
1. 💜 Dermatology-Backed AI: `lavender` + `fa-microscope`
2. 💚 Carefully Curated: `mint` + `fa-leaf`
3. 💗 Less is More: `rose` + `fa-heart`

### Service Icons
Service cards support custom icons with gradient backgrounds:
- `fa-camera` - AI Analysis
- `fa-clipboard-question` - Quiz
- `fa-flask` - Routine/Products
- `fa-chart-line` - Results/Progress
- `fa-mobile-screen` - App/Digital
- `fa-user-doctor` - Dermatology/Expert

### Trust Bar Icons (Hero Section)
Small icons that show credibility and trust:
- `fa-shield-check` - Privacy Protected
- `fa-award` - Certified/Awarded
- `fa-star` - Highly Rated
- `fa-users` - Community/Social Proof
- `fa-lock` - Secure/Safe
- `fa-check-circle` - Verified/Approved
- `fa-heart-pulse` - Health-focused
- `fa-globe` - Worldwide/International

---

## 🖼️ Placeholder System

### Automatic Placeholders

**Services without images show:**
- Gradient background (lavender + rose blend)
- Large circular icon badge (80px)
- Service title text
- Smooth hover animations

**Reviews without photos show:**
- Circular gradient badge
- Customer's first initial
- Same styling as actual photos
- Professional appearance

---

## 💡 Design Tips

### Color Harmony
- Use images with soft, natural lighting
- Avoid overly saturated colors
- Prefer whites, pastels, and skin tones
- Match the Aura palette: Lavender, Rose, Mint

### Composition
- Center important elements
- Leave breathing room around subjects
- Use consistent styling across all images
- Professional but approachable aesthetic

### Branding
- Showcase real products when possible
- Use lifestyle shots showing product use
- Include diverse, representative models
- Maintain clean, minimal backgrounds

---

## 🚀 Quick Start Checklist

- [ ] Upload hero image (person or product)
- [ ] Add service card images (3 products)
- [ ] Optional: Add customer review photos
- [ ] Optional: Upload custom logo
- [ ] Test responsive display on mobile
- [ ] Verify all alt text is descriptive
- [ ] Check image loading speed

---

## 📚 Resources

### Free Stock Photos
- **Unsplash**: High-quality skincare/beauty photos
- **Pexels**: Free lifestyle and product images
- **Shopify Burst**: E-commerce focused stock photos

### Icon Reference
- **Font Awesome Gallery**: https://fontawesome.com/icons
- Search by category: "medical", "beauty", "science"

### Image Optimization
- **TinyPNG**: Compress images before upload
- **Squoosh**: WebP conversion tool
- **Canva**: Create custom graphics and badges

---

## 🔧 Technical Notes

### Liquid Image Filters
All images use Shopify's built-in optimization:
```liquid
{{ image | image_url: width: 800 }}
```

### Responsive Images
Images automatically scale on mobile devices with CSS:
```css
.hero-image { width: 100%; height: auto; }
```

### Lazy Loading
Hero images use `loading="eager"` for immediate visibility.
Other images lazy load for performance.

---

## 💬 Support

Need help adding images?
1. Check Shopify's Image Upload Guide
2. Review theme customization docs
3. Test in theme preview mode first
4. Contact theme support for custom needs

---

**Version**: 1.0
**Last Updated**: 2025-10-28
**Theme**: Aura AI Skincare
