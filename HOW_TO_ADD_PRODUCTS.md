# How to Add Products to VALEN

Adding a new product takes about 2 minutes. You only edit one file: **products.json**

## Steps

1. Open `products.json` in any text editor (Notepad, TextEdit, VS Code, etc.)
2. Copy the block below and paste it at the very top of the list, after the opening `[`
3. Fill in your details
4. Save the file
5. Upload the updated `products.json` to GitHub — your site updates automatically

## Product template (copy this)

```json
{
  "id": "13",
  "slug": "your-product-name",
  "name": "Product Name",
  "brand": "Brand Name",
  "category": "tech",
  "price": "£99.99",
  "onSale": false,
  "salePrice": "",
  "image": "https://your-image-url.jpg",
  "images": ["https://your-image-url.jpg"],
  "shortReview": "One or two sentences for the product card.",
  "fullReview": "Your full review here.\n\nYou can add paragraph breaks using \\n\\n",
  "verdict": "One punchy closing line.",
  "whyIRecommend": "Why you specifically recommend this product.",
  "pros": ["Pro one", "Pro two", "Pro three"],
  "cons": ["Con one", "Con two"],
  "scores": { "overall": 9.0, "performance": 9, "value": 8, "quality": 9, "easeOfUse": 9 },
  "platforms": ["tiktok", "instagram"],
  "platformLinks": {
    "tiktok": "https://tiktok.com/your-video-url",
    "instagram": "https://instagram.com/your-post-url"
  },
  "amazonLink": "https://amazon.co.uk/your-affiliate-link",
  "trending": false,
  "featured": false,
  "tags": ["tag1", "tag2"]
},
```

## Category options
`tech` · `kitchen` · `fitness` · `beauty` · `home` · `gaming` · `pets` · `more`

## Platform options
`tiktok` · `instagram` · `youtube` · `pinterest` · `facebook`

## Tips
- The `id` must be unique — just increment the number each time
- The `slug` is used in the URL — use lowercase with hyphens, no spaces
- Set `"trending": true` to show the 🔥 badge
- Set `"onSale": true` and fill in `salePrice` to show the 💸 badge
- Set `"featured": true` to show on the homepage Featured section
- For images, you can use any public image URL or upload images to your GitHub repo and use the raw URL
