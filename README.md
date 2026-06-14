# Angel One Vercel Callback Page

A minimal static site you can deploy to Vercel and use as the SmartAPI redirect URL.

## Files
- `index.html` - landing page
- `callback/index.html` - redirect/callback route
- `styles.css` - shared styling

## Deploy to Vercel
1. Push this folder to GitHub or open it as its own repo.
2. Import the repo into Vercel.
3. Keep the default framework detection as static if Vercel asks.
4. After deploy, use the live URL ending in `/callback` as the SmartAPI redirect URL.

## Example redirect URL
If Vercel gives you `https://my-app.vercel.app`, use:
- `https://my-app.vercel.app/callback`
