# Biker Zone Garage – AI search visibility plan

## What we found (Dec 2026)
- No web presence beyond social media: searching the English and Arabic names found no website, no directory listings and no articles.
- An unrelated "Biker Zone" motorsport event brand exists (Cairo Festival City), so AI tools could mix the two up. Always write "Biker Zone Garage – Madinaty".
- The Instagram bio (@biker_zone96) is Arabic only, with no address, services or website. The address and phone number appear only in post captions.
- The name is written several ways: Biker Zone Garage / بايكر زون جراج / biker_zone96, and the Facebook Page name has an extra space at the end.
- The scooter tuning reel (Dec 2) reached 26,059 accounts. Detailing reels reach about 200.
- About 514 Facebook followers, mostly in Cairo, with Alexandria second.

## Actions, most important first
1. **Complete your Google Business Profile.** See `google-maps-seo-guide.md`.
2. **Add Bing Places and Apple Business Connect listings** (ChatGPT search uses Bing, Siri uses Apple Maps), plus Yellow Pages Egypt and MisrConnect. Use exactly the same name, address and phone everywhere.
3. **Build a simple bilingual one-page website** with an FAQ and the structured data below.
4. **Fix the Instagram and Facebook profiles:** one name everywhere, a bilingual bio with the area and services, a website or Maps link, and complete About and hours sections.
5. **Get Google reviews that mention specifics:** the bike model, the service and the area. Reply to every review.
6. **Write captions that answer questions:** service + bike model + location in Arabic and English (see `biker-zone-captions.md`). Make more scooter-tuning content, and post reels to YouTube with descriptive titles.
7. **Get mentioned in rider communities:** Egyptian motorcycle and scooter Facebook groups, and Reddit (r/Egypt, r/Cairo).
8. **Check every month:** ask ChatGPT, Gemini and Perplexity "best motorcycle garage in New Cairo", "ورشة سكوتر في مدينتي" and "Hayabusa service Cairo", and note whether you appear.

## Instagram bio
```
🏍️ صيانة وتعديلات موتوسيكلات وسكوترات | ديتيلنج | قطع غيار
Motorcycle & scooter repair • Madinaty, New Cairo
📍 مدينتي – كرافت زون – بلوك 6 | 📞 01503365055
```

## Website structured data (replace the URL and hours placeholders)
```html
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"MotorcycleRepair",
 "name":"Biker Zone Garage","alternateName":"بايكر زون جراج",
 "telephone":"+201503365055","url":"https://YOUR-SITE",
 "address":{"@type":"PostalAddress","streetAddress":"Craft Zone, Block 6",
   "addressLocality":"Madinaty","addressRegion":"Cairo","addressCountry":"EG"},
 "areaServed":["Madinaty","New Cairo","Cairo"],
 "openingHours":"Sa-Th 12:00-22:00",
 "sameAs":["https://www.instagram.com/biker_zone96",
           "https://maps.app.goo.gl/VfzLahxNZGCgQ4dPA"]}
</script>
```
