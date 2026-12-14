<!-- Labo mission: performance -->
# Images that stop slowing your site down: 7 settings
1. Measure first: PageSpeed Insights on mobile, note the LCP (target: under 2.5 s).
2. Resize to the real display size: a 4000 px photo shown at 800 px is wasted weight.
3. Convert to WebP or AVIF: often 30 to 70% lighter than JPEG at the same quality.
4. Set width and height on every image: the page no longer "jumps" while loading.
5. Add loading="lazy" to images below the fold, never to the main image at the top.
6. Give the main image fetchpriority="high" so it arrives first.
7. Measure again: if LCP does not drop, the problem is elsewhere (font, script, server).
