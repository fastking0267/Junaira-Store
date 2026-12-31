# Junaira Store

একটি হালকা, অফলাইন-রেডি Progressive Web App (PWA) যা দৈনন্দিন মুদি দোকানের হিসাব ও পরিচালনার জন্য তৈরি।

## ফাইল কাঠামো

- `index.html` — মূল অ্যাপ (HTML, CSS ও JavaScript)
- `manifest.json` — PWA মেটাডেটা ও আইকন কনফিগারেশন
- `sw.js` — সার্ভিস ওয়ার্কার (`index.html`-এর জন্য network-first এবং ফন্ট/আইকনের জন্য cache-first)
- `fonts/` — লোকাল WOFF ফন্ট (`Plus Jakarta Sans` ও `Noto Sans Bengali`)
- `favicon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png` — অ্যাপ আইকন

## আপডেট ও ক্যাশ পরিচালনা

- অ্যাপ অনলাইনে খুললেই `sw.js` নতুন `index.html` নিয়ে আসে।
- ফন্ট বা আইকন পরিবর্তন করলে `sw.js`-এ `CACHE` ভার্সন (যেমন `junaira-v6` → `junaira-v7`) বাড়িয়ে দিন।
- হোম স্ক্রিনের আইকন বা নাম আপডেট না হলে অ্যাপটি একবার আনইনস্টল করে পুনরায় ইনস্টল করুন।

## ডেপ্লয়মেন্ট

GitHub Pages বা যেকোনো স্ট্যাটিক হোস্টিংয়ে `Main` ব্রাঞ্চ থেকে সরাসরি ডেপ্লয় করা যাবে। কোনো বিল্ড স্টেপ প্রয়োজন নেই।
