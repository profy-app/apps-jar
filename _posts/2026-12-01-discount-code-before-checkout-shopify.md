---
layout: post
title: "How to Apply Discount code Before Checkout in Shopify"
date: 2026-12-01 01:00:00 +0000
permalink: /blog/apply-discount-code-before-checkout-shopify/
excerpt: "How to Apply Discount code Before Checkout in Shopify"
---

You can easily create discount codes in Shopify, but there are a few limitations when promoting and applying them:

1. **Discounts Are Applied at Checkout:** Customers must wait until checkout to enter and apply a discount code.
2. **Limited Promotion Options:** Shopify doesn’t provide a built-in way to prominently promote discount codes across your storefront.
3. **Manual Code Entry:** Customers must manually enter the discount code at checkout for the discount to be applied, adding an extra step to the shopping experience.

### Method 1: Generating and promoting a Shareable Discount link

Shopify Admin also allows you to create shareable discount links that automatically apply the discount code at checkout when customers visit your store using the link.

You can create a shareable discount link in Shopify by following these steps:

1. Navigate to **Discounts** in your Shopify Admin.
2. Select the discount you want to share to open its edit page.
3. At the top of the page, click **Promote** and select **Get a shareable link** from the dropdown.
4. A popup will appear displaying the shareable discount link along with a QR code that you can use to promote the discount.

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/shareable-discount-link.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*df4UitPD99Idkr9NX1aEtw.png" alt="Shareable discount link" loading="lazy"
    decoding="async">
  <figcaption>Shopify admin option to create sharable discount link</figcaption>
</figure>

### Problems with Shareable Discount Link

1. **Limited to Link-Based Promotions:** Shareable discount links are best suited for promotional emails and campaigns where customers can redeem discounts through a dedicated link. However, discounts **won’t be applied** automatically when **customers visit your store directly** through search engines, bookmarks, or other sources.
2. **No On-Store Discount Promotion:** Shopify doesn’t provide a **built-in way to promote discount codes** within your storefront, which can leave customers unaware of available offers or unsure how to redeem them.
3. **Single Discount Per Link:** Each shareable discount link is associated with only one discount code, making it **difficult to promote multiple discount** offers through a single link.

### Method 2: Adding a Coupon Code Product Page Banner (Recommended)

<figure>
  <img src="/assets/blog/moving-banner-marquee/profy-app-page.webp"
  data-zoom-src="https://miro.medium.com/v2/resize:fit:1400/format:webp/1*B-MbYmbPKdUcLSMKk6ysJw.png" alt="Profy Banner and Countdown Timer app page" loading="lazy"
    decoding="async">
  <figcaption>Profy Banner & Countdown Timer on the Shopify App Store</figcaption>
</figure>

Link: [https://apps.shopify.com/profy-promo-bar](https://web.archive.org/web/20250210230936/https://apps.shopify.com/profy-promo-bar?ref=contact)

The [**Profy Banner & Countdown Timer**](https://apps.shopify.com/profy-promo-bar?utm_source=chatgpt.com) Shopify app lets you create **coupon code banners** to promote discount codes anywhere on your storefront.

When customers click the coupon code banner, the discount code is **automatically applied to their cart** and **copied to their clipboard**. A confirmation message is also displayed to inform customers that the discount has been applied successfully.

The app also offers targeting options that let you **display coupon code banners on specific product pages**. For example, you can show a discount banner only on products belonging to a particular collection where the discount is applicable.

### Creating Coupon Code banners

Navigate to the app’s **Home** page and click the **Create New Banner** button to create a coupon code banner.

<figure>
  <img src="/assets/blog/countdown-timer/create-new-banner.webp" data-zoom-src="/assets/blog/countdown-timer/create-new-banner.webp" alt="Click on Create New Banner" loading="lazy"
    decoding="async">
  <figcaption>Click on Create New Banner</figcaption>
</figure>

For banner placement, select **Top/Bottom Bar** if you want to promote a sitewide coupon code across all pages of your store. This is ideal for discounts that are applicable to all products.

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/top-placement.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*cHqeAVbiz22J56YZs-KA8w.png" alt="Top Placement" loading="lazy"
    decoding="async">
  <figcaption>Top Placement</figcaption>
</figure>

To display the coupon code banner in a specific section of a page, such as the product page, select **Inside Page Section** as the banner placement.

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/inside-page-section-placement.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*DePHzDQ9syWU_oBnJb0xGA.png" alt="Inside Page Section Placement" loading="lazy"
    decoding="async">
  <figcaption>Inside Page Section Placement</figcaption>
</figure>

Select **Coupon Code** from the available banner types to create a coupon code banner.

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/coupon-code-option.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*wIA14FXfxbgKXFn3_vE8PQ.png" alt="Option selection" loading="lazy"
    decoding="async">
  <figcaption>Option selection</figcaption>
</figure>

### Configuring Coupon Details for the Banner

In the **Banner Setup** tab, select the discount code you want to associate with the banner. The app automatically displays the list of discount codes created in your Shopify Admin.

You can also customize the confirmation message displayed when customers click the coupon code using the **Coupon Copied Message** field.

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/banner-configuration.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*bkfwp-7GjOmrmRTEUwUF8Q.png" alt="Banner configuration" loading="lazy"
    decoding="async">
  <figcaption>Banner configuration</figcaption>
</figure>

### **Displaying the Coupon Banner on Eligible Product Pages**

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/banner-targeting.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*aVDZ9uejF6IlBllVUuIP-g.png" alt="Banner Targeting Setup" loading="lazy"
    decoding="async">
  <figcaption>Banner Targeting Setup</figcaption>
</figure>

If a discount code is applicable only to a specific collection, you may want to display the coupon code banner exclusively on product pages belonging to that collection.

You can configure this using the **Advanced Targeting** tab by adding the collection URL. For example, if the collection URL is `/collections/best-seller`, the coupon code banner will appear only on product pages associated with the **Best Seller** collection.

This ensures customers see relevant discount offers and avoids confusion caused by displaying coupon codes on products where they are not applicable.

### Controlling coupon banner placement

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/visibility-settings.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*q_PbSlF-Cihoyhf3qzO_qg.png" alt="Visibility Settings" loading="lazy"
    decoding="async">
  <figcaption>Visibility Settings</figcaption>
</figure>

You can configure the banner placement from the **Visibility Settings** tab.

- **Top/Bottom Bar:** Choose whether to display the banner at the top or bottom of the screen. You can also enable the **Sticky** option to keep the banner visible while customers scroll through the page.
- **Inside Page Section:** Choose **Above Cart Button** or **Below Cart Button** to automatically position the coupon code banner near the Add to Cart button.

You can further customize the banner’s position by adding the app block through the Shopify theme editor and placing it in your preferred section.

<figure>
  <iframe width="100%" height="415" src="https://www.youtube.com/embed/TRsiswiiWlg?si=ptLHGOjiYpMLWHyG&amp;start=40" title="Adding app block to theme" frameborder="0" loading="lazy" fetchpriority="low"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption>Adding app block to theme</figcaption>
</figure>

### Final Result

Once the coupon code banner is configured and activated, it will appear on your Shopify storefront in the selected placement. Customers can click the banner to **automatically apply the discount code** to their cart on eligible product pages.

<figure>
  <img src="/assets/blog/coupon-code-before-checkout/final-result.webp" data-zoom-src="https://miro.medium.com/v2/format:webp/1*Qn5LXoulrtfSw5DMaDEI6g.png" alt="Product page with Coupon code banner" loading="lazy"
    decoding="async">
  <figcaption>Product page with Coupon code banner</figcaption>
</figure>
