# RunMate SA

RunMate SA is a runnable MVP prototype for a South African errand marketplace connecting customers with verified runners.

## What this is

This prototype runs in your web browser. It is designed to look and feel like a mobile app, but you do not install it from the App Store or Google Play yet.

## Where to open the terminal

Open a terminal in the folder that contains this project. If you use VS Code, open the project folder and choose **Terminal → New Terminal** from the top menu.

## Run locally

```bash
npm install
npm start
```

After `npm start` prints that the prototype is running, open this address in your browser:

<http://localhost:4173>

Keep the terminal open while you use the app. Closing the terminal stops the local server.

## Prototype scope

- Customer onboarding, signup, home, order posting, job details, orders, chat, wallet and profile flows.
- Runner discovery, filters, accepted-job controls and status timeline flows.
- Admin dashboard concept with operational statistics, action controls, database collection names and future feature roadmap.
- Mobile-first visual system using emerald green (`#10B981`), white, dark gray (`#111827`), rounded cards, subtle shadows and Material-style controls.

## Troubleshooting

If `http://localhost:4173` does not open, make sure `npm start` is still running in the terminal. If port `4173` is busy, run the app on another port:

```bash
PORT=3000 npm start
```

Then open <http://localhost:3000>.
