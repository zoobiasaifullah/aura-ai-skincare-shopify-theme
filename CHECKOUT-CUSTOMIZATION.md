# Aura AI Skincare - Checkout Customization Guide

## Customizing Your Shopify Checkout

Since you're on a standard Shopify plan, checkout customization is done through the Shopify Admin settings.

### Step 1: Access Checkout Settings

1. Go to your Shopify admin: https://aura-aii.myshopify.com/admin
2. Navigate to **Settings** → **Checkout**

### Step 2: Customize Branding

#### Colors to Match Aura Brand:
- **Accent Color** (buttons): `#A78BFA` (Lavender)
- **Button Text Color**: `#FFFFFF` (White)
- **Error Color**: `#F03E6D` (Rose)

#### Typography:
- **Headings Font**: "Inter" or "System" (closest to your site)
- **Body Font**: "Inter" or "System"

### Step 3: Add Custom Logo
1. Upload your Aura logo in the checkout settings
2. Recommended size: 450 x 150 pixels (transparent PNG)

### Step 4: Checkout Language Customization
You can customize checkout text by going to:
**Settings** → **Checkout** → **Manage checkout language**

Suggested customizations:
- Change "Continue to shipping" to match your brand voice
- Customize success messages

### Step 5: For Shopify Plus (Advanced Customization)

If you upgrade to Shopify Plus, you can fully customize checkout with:

```liquid
<!-- Add to checkout.liquid -->
<style>
  /* Aura Checkout Styling */
  body {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(180deg, #FFF9FB 0%, #F8F4FB 100%);
  }
  
  .btn {
    background: linear-gradient(135deg, #A78BFA 0%, #7C5CE8 100%) !important;
    border-radius: 8px !important;
    font-weight: 600 !important;
  }
  
  .btn:hover {
    background: linear-gradient(135deg, #7C5CE8 0%, #6B46D8 100%) !important;
  }
  
  .main__header {
    background: rgba(255, 255, 255, 0.95) !important;
  }
</style>
```

### Quick Setup (Non-Plus):

1. **Logo**: Upload in Settings → Checkout → Style
2. **Primary Color**: Set to `#A78BFA`
3. **Background**: Keep default white/light
4. **Font**: Use "Inter" if available, or "Helvetica"

### Testing Your Checkout:
Add a product to cart and proceed to checkout to see your customizations.

---

**Note:** Full HTML/CSS checkout customization requires Shopify Plus ($2,000/month). For standard plans, use the Settings → Checkout → Customize options available.
