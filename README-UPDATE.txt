TAJ DASHBOARD UPDATE: GOOGLE AND OTHER TOOLS (ONE FILE)
=======================================================
This update replaces ONE file only: admin/index.html (the dashboard).
You do not touch any other file. Your products, photos, settings and login stay exactly as they are.

STEP 1 - UPLOAD THE ONE FILE
1. Extract this zip on your computer. You will see a folder "admin" with one file "index.html".
2. On GitHub open your repository, click the folder "admin" (so you are inside it).
3. Click Add file > Upload files, drag this index.html into the page, then Commit changes.
   (It replaces the old dashboard file.)
4. Wait 2 minutes. Open https://tajartificialjewelry.com/admin/ , press Ctrl+F5 and log in as usual.

STEP 2 - PRESS "SAVE CHANGES" ONCE
In the dashboard press "Save changes" once. This rebuilds your website pages with the new features, and creates the product feed file.

STEP 3 - CONNECT THE TOOLS (Dashboard > Integrations tab)
Type the ID, press Save changes. The code goes into every page. Leave a box empty to keep that tool off.
- Google Search Console: add property (URL prefix) > HTML tag > copy only the content="..." value > paste it > Save changes > press Verify in Search Console > submit sitemap.xml.
- Google Merchant Center: claim your website with the verification code (or leave it empty if the Search Console code is already the same). Add the product feed address shown in the tab (your-site/feeds/google-merchant.xml) as a "Scheduled fetch" data source.
  IMPORTANT: Google's list of countries for Shopping ads and free listings did not include Pakistan when checked (December 2026). You can still verify and add the feed, but products only show in countries Google supports and where you deliver.
- Google Analytics 4: paste the Measurement ID (G-XXXXXXXXXX).
- Google Tag Manager: paste the Container ID (GTM-XXXXXXX). If you use Tag Manager, put Analytics inside it and leave the Analytics and Ads boxes empty, otherwise visits are counted twice.
- Google Ads tag: paste the Tag ID (AW-XXXXXXXXXX).
- Meta Pixel (Facebook and Instagram ads): paste the Pixel ID (numbers).
- Visitor consent: tick the box to show a cookie notice. Analytics and ads tags collect data only after the visitor accepts.
Tracked automatically: product views, WhatsApp order clicks, message-form sends.

STEP 4 - PAGE AND PRODUCT META TITLES AND DESCRIPTIONS (also new)
- Dashboard > SEO tab > "Fill every page with the suggested text" (then edit if you like), or type your own for each page and category.
- Dashboard > Products > "Import product SEO (CSV)": choose taj-product-meta-import.csv. Row No. 1 = first product in the dashboard list. Tick "Also change product names from the file" if you want the names in the file.
- Press Save changes.

IF SOMETHING GOES WRONG
Your older dashboard file is kept by GitHub. Open admin/index.html on GitHub > History > pick the older version to go back.
