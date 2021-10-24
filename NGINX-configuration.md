# Caching

The idea is that we send **no-cache** headers for **HTML** files (actually, we have a single html file - **index.html**) and cache everything else.

We do this because all files (JS/CSS/SVG) are meant to have names with hash (e.g. main.**c6cc0a5e**.chunk.css), so once this files change (when app updates), the hash will be changed as well, so new files will not be in cache.

We do not cache `index.html` so that it will be always re-requested by the browser, and once app is updated, the browser will know it when user opens the page next time.