# GA Water & Sewer Specs

Searchable database of water and sewer specifications for Georgia counties and cities.

## Deploy to Vercel (step by step)

### 1. Create a GitHub account (if you don't have one)
- Go to https://github.com and sign up

### 2. Create a new repository
- Click the **+** button (top right) → **New repository**
- Name it: `ga-water-sewer-specs`
- Make it **Private** (unless you want it public)
- Click **Create repository**

### 3. Upload these files
- On your new repo page, click **"uploading an existing file"**
- Drag and drop ALL the files and folders from this project
- Click **Commit changes**

### 4. Connect to Vercel
- Go to https://vercel.com and sign up with your GitHub account
- Click **Add New → Project**
- Find and select your `ga-water-sewer-specs` repo
- Framework Preset should auto-detect **Vite**
- Click **Deploy**
- Done! You'll get a live URL like `ga-water-sewer-specs.vercel.app`

### 5. Make updates anytime
- Edit files directly on GitHub (click any file → pencil icon)
- Or upload new versions of files
- Vercel auto-deploys every time you save changes

## Edit the specs data
All specification data is in `src/App.jsx` in the `SPECS_DATA` array at the top of the file. Each entry looks like:

```javascript
{
  id: 1,
  jurisdiction: "City Name",
  county: "County",
  type: "Water & Sewer",
  waterSpecs: { ... },
  sewerSpecs: { ... },
  contactInfo: "...",
  standardRef: "...",
  lastUpdated: "2024-06",
  notes: "...",
  verified: true  // or false
}
```

## Run locally (optional)
```bash
npm install
npm run dev
```
