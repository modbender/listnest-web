# ListNest Web Redirect

This is a simple redirect page for ListNest share links.

## Purpose
When users share a shopping list via WhatsApp or other chat apps, custom URL schemes (`listnest://`) are not clickable. This page provides an HTTPS URL that redirects to the app.

## Setup

1. Create a new **public** GitHub repository (e.g., `listnest-web`)
2. Push this folder's contents to that repo
3. Go to repo Settings → Pages → Enable GitHub Pages from `main` branch
4. Your URL will be: `https://YOUR_USERNAME.github.io/listnest-web`

## Update App Code

After deploying, update `services/sharing.ts` with your GitHub Pages URL:

```typescript
const WEB_REDIRECT_URL = 'https://YOUR_USERNAME.github.io/listnest-web';
```

## Android App Links (Optional)

To enable direct app opening without browser redirect:

1. Get your SHA256 fingerprint:
   ```bash
   keytool -list -v -keystore your-keystore.jks
   ```

2. Update `.well-known/assetlinks.json` with the fingerprint

3. Add to `app.config.js`:
   ```javascript
   android: {
     intentFilters: [{
       action: "VIEW",
       autoVerify: true,
       data: [{
         scheme: "https",
         host: "YOUR_USERNAME.github.io",
         pathPrefix: "/listnest-web"
       }],
       category: ["BROWSABLE", "DEFAULT"]
     }]
   }
   ```
