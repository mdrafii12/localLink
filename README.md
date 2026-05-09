# LocalLink PWA – Installation Guide

## 📁 File Structure
```
locallink-pwa/
├── index.html          ← Main app (open this in browser)
├── manifest.json       ← PWA manifest
├── sw.js               ← Service worker (offline support)
├── offline.html        ← Offline fallback page
├── icons/              ← App icons (all sizes)
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── splash/             ← iOS splash screens
    ├── splash-390x844.png
    ├── splash-414x896.png
    └── splash-375x812.png
```

## 🚀 How to Install on Your Mobile

### Option A: Use a free hosting service (Recommended)

1. Upload all files (keep the folder structure) to any of these:
   - **Netlify Drop**: drag-and-drop at netlify.com/drop
   - **GitHub Pages**: push to a GitHub repo, enable Pages
   - **Vercel**: drag folder at vercel.com

2. Open the URL on your phone in Chrome (Android) or Safari (iOS)

3. Follow the install prompt below ↓

---

### Android (Chrome)
1. Open the app URL in Chrome
2. Tap the **"Install App"** banner that appears at the bottom
   — OR —
   Tap the **⋮ menu → "Add to Home screen"**
3. Tap **Install** in the popup
4. LocalLink appears on your home screen like a native app!

### iPhone / iPad (Safari)
1. Open the app URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share button ↑** at the bottom
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add** in the top right
5. LocalLink appears on your home screen!

---

## ✅ PWA Features Included

| Feature | Status |
|--------|--------|
| Home screen install | ✅ Android banner + iOS hint |
| App icon (all sizes) | ✅ 72px to 512px |
| Splash screen | ✅ Orange branded screen |
| Offline support | ✅ Service worker caches app shell |
| Offline fallback page | ✅ Friendly offline message |
| Status bar themed | ✅ Orange (#FF6B35) |
| Fullscreen / standalone | ✅ No browser chrome |
| Safe area support | ✅ Notch / home bar aware |
| Deep link shortcuts | ✅ Auto & Cab quick-book |
| Online/offline toast | ✅ Network status alerts |
| Background sync ready | ✅ Booking queue placeholder |
| Push notifications ready | ✅ Notification handler included |

## ⚠️ Important Notes

- The service worker **requires HTTPS** to activate (works on localhost too)
- On a local file:// URL, the service worker won't register — use a server
- For `localhost` testing: `python3 -m http.server 8080` then open `http://localhost:8080`
