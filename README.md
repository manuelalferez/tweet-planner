# Tweet Planner

A minimalist web application for planning and scheduling your X (formerly Twitter) content. Plan your tweets ahead of time with a clean and intuitive interface.

![Tweet Planner Screenshot](https://ik.imagekit.io/manuelalferez/tweet-planner/SCR-20241213-rozn_8VX5vwTHm.png?updatedAt=1734117258968)

## Features

- 📝 Compose tweets with a clean, distraction-free interface
- 🖼️ Drag and drop image uploads
- 📅 Schedule tweets for future posting
- 🔄 Automatic date suggestions and readability
- 💾 Local storage for saving drafts
- 📱 Fully responsive design
- 🌙 Copy images and text with one click
- 🎯 Direct posting to X/Twitter
- 📊 Track scheduled tweet count
- 🔽 Collapsible tweet list

## Usage

1. Write your tweet in the text area
2. Add images by dragging and dropping or clicking the upload area
3. Click "Schedule Tweet" to save it
4. Access your scheduled tweets in the dropdown section
5. Click "Tweet Now" when you're ready to post

## Development

This is a vanilla JavaScript application using:

- TailwindCSS for styling
- Local Storage for data persistence
- Modern ES6+ JavaScript
- Heroicons for icons

## Deployment

The app is a static React build served by Cloudflare Workers static assets at
[tweet-planner.manuelalferez.com](https://tweet-planner.manuelalferez.com) (config in `wrangler.jsonc`).

Every push to `main` builds and deploys through GitHub Actions
(`.github/workflows/deploy.yml`, secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`).

To deploy by hand:

```bash
npm ci
CLOUDFLARE_ACCOUNT_ID=ac40328696a5541f4af4d29417fe6542 npm run deploy
```

No API keys are needed: tweets are stored in the browser (IndexedDB) and "Tweet Now" opens X's tweet intent.

## License

This project is licensed under the Creative Commons Attribution-NonCommercial 4.0 International License - see the [LICENSE](LICENSE) file for details.
