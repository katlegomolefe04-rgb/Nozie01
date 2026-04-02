# Netlify Deployment Guide for SA MVP Mock Store

This guide deploys a lightweight React + Vite SPA mock storefront to Netlify.

Prerequisites
- A GitHub repository containing the mock-store scaffold (as described in prior messages)
- A Netlify account (free tier OK)

1) Prepare the repository
- Ensure the scaffold includes:
  - mock-store/package.json with build script
  - mock-store/vite.config.js
  - mock-store/dist output after build (Netlify will create this during build)

2) Netlify deployment steps
- Sign in to Netlify
- Click "New site from Git"
- Connect to your Git provider (GitHub)
- Select the mock-store repository
- Branch to deploy: main (or your default)
- Build command: npm run build
- Publish directory: dist
- (Optional) Add a Netlify Toml for advanced settings:
  - See netlify.toml example in the repository root

3) Netlify Toml (optional)
netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "18"

4) Validate
- After deployment, Netlify provides a live URL.
- Open the URL and verify:
  - Routes: /, /catalog, /product/:id, /cart, /checkout, /account
  - Mock data loads and navigation works
  - No real payments; this is a static mock storefront
