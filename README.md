# YourWall Privacy Policy

This repository contains the public, bilingual privacy-policy website for the YourWall Android app (package app.yourwall).

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/ (root)**.
4. Save and wait for the first deployment to complete.

The expected URL is:

https://latuyenliet.github.io/yourwall-privacy/

The page is a static website. It does not load third-party fonts, analytics scripts, advertising scripts or external images.

## Keep the policy accurate

The policy was written against the YourWall source available in the private latuyenliet/YourWall repository on 30 December 2026. Review and update it whenever the app adds or changes permissions, SDKs, network services, analytics, advertising, account functionality, cloud sync, or data handling.

The current policy describes:
- Local photo/video imports and app-private copies.
- Read-only folders linked through Android Storage Access Framework.
- Local albums, schedules, settings, crop preferences and saved place pins.
- Optional foreground/background location and Google Play services geofencing.
- Map tile requests to OpenFreeMap through MapLibre.
- Optional one-time tips through Google Play Billing.
- No YourWall account, developer-operated backend, ads or analytics in the inspected source.

The policy website URL must also be added to the app's Google Play store listing. Google Play requires a privacy-policy link or text to be accessible from inside the app as well; the current website publication does not add that in-app link automatically.

## Deployment status

GitHub Pages is configured to publish from `main` at the repository root (`/ (root)`). No custom GitHub Actions workflow is required for the branch-based publishing mode. GitHub may take a few minutes to build and publish the first version.

After enabling Pages, verify the site in a private/incognito browser window:

https://latuyenliet.github.io/yourwall-privacy/

A successful deployment should show the privacy-policy page over HTTPS. Do not submit the URL to Google Play until it opens without a GitHub sign-in prompt or 404 response.
