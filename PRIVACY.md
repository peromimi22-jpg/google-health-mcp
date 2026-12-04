# Privacy Policy — Health MCP

Health MCP is a personal, single-user application. It is operated by its owner for their own use only.

## Data accessed

The app reads health data from the owner's Google Health account via the Google Health API, read-only:

- Sleep sessions and sleep stages
- Resting heart rate and heart-rate variability (HRV)
- Activity and fitness data (steps, distance, active minutes, workouts)

No other data is accessed. The app does not read, write, or modify any other Google account data.

## How data is used

The data is used solely to show the owner their own recovery and health trends through their personal AI assistant. It is not used for advertising, analytics, or any other purpose.

## Data storage and sharing

- Data passes through the owner's own Cloudflare Worker and is cached only in the owner's own Cloudflare KV namespaces.
- Data is not sold, shared, or disclosed to any third party.
- No data is stored outside the owner's own accounts (Google Health and Cloudflare).

## Data retention

Cached data may be retained in the owner's Cloudflare KV namespaces until the owner deletes it. Google Health data itself remains in the owner's Google account and can be managed or deleted there at any time.

## Contact

Questions about this policy can be directed to the app owner at the support email listed on the Google Cloud consent screen.
