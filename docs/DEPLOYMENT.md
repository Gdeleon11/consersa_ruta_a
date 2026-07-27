# Vercel Deployment Guide — CONSERSA Ruta A

## Overview
This static site is optimized for deployment on **Vercel** via automatic GitHub integration from repository `Gdeleon11/consersa_ruta_a`.

## Deployment Configuration
- **Repository**: `https://github.com/Gdeleon11/consersa_ruta_a.git`
- **Production Branch**: `main`
- **Framework Preset**: `Astro`
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Node.js Version**: 18+ or 20+

## Step-by-Step Vercel Connection Steps
1. Log into your **Vercel Dashboard** (`https://vercel.com`).
2. Click **"Add New..."** -> **"Project"**.
3. Import the GitHub repository **`Gdeleon11/consersa_ruta_a`**.
4. Select Framework: **Astro** (Vercel automatically detects `astro.config.mjs`).
5. Ensure Build Settings:
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. Click **Deploy**.
7. Vercel will automatically generate a production URL (e.g., `https://consersa-ruta-a.vercel.app`).

## Headers & Performance
Custom security headers and static video caching rules are defined in `vercel.json`.
