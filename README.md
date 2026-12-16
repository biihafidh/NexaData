# NexaData

A private, personal Deriv trading workspace.

## Current build

- Responsive trading dashboard UI.
- Clearly labelled demo-only environment.
- Simulated market chart and virtual demo balance.
- Simulated Rise/Fall practice trades.
- Demo strategy start/pause control.
- Risk-awareness messaging and Deriv connection information.

## Important limitations

This initial version does **not** connect to Deriv, retrieve live prices, or place real trades. All market values, chart movements, account balances and trade outcomes are simulated locally in the browser.

A real Deriv integration requires an approved Deriv application ID and a secure OAuth authorization flow using Deriv's official API. Never put a personal Deriv password or long-lived API token in frontend code. Real trading should remain disabled until authorization, account permissions, contract validation, risk limits and testing are implemented.

## Deploy on Vercel

Import the GitHub repository `biihafidh/NexaData` into Vercel. This is a static website; no build command is required and the output directory is the repository root.

