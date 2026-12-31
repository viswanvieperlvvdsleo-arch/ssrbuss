# SSR Website Clean Bundle (No App Pages / No PWA)

This bundle contains the complete public marketing website from `ssr-main` with **all app-download pages, PWA service workers, and app portals completely stripped out**.

---

## 📂 Bundle Structure

```text
website-bundle/
├── app/
│   ├── home/page.js                   <-- Full website landing page (access at /home)
│   ├── root-page-replacement/page.js  <-- Full website landing page if you want it at root /
│   ├── about-us/page.js               <-- About Us page
│   ├── why-us/page.js                 <-- Why Us page
│   ├── services/
│   │   ├── page.js                    <-- Services overview
│   │   └── functional/page.js         <-- Interactive functional modules carousel
│   ├── showcase/page.js               <-- Animated showcase / portfolio grid
│   ├── contact-us/page.js             <-- Contact form with confetti & lead storage
│   ├── admin/page.js                  <-- Admin dashboard & CMS controls
│   ├── training/page.js               <-- Redirect route to /#services
│   ├── placements/page.js             <-- Redirect route to /#services
│   ├── development/page.js            <-- Redirect route to /#services
│   └── api/
│       ├── contact/route.js           <-- Saves contact inquiries
│       └── cms/route.js               <-- Global CMS content storage
└── components/
    └── Navbar.jsx                     <-- Navigation bar with "App Download" link REMOVED
```

---

## 🚀 How to Add This to `C:\business ssr - Copy`

### Step 1: Copy Website Routes
Open your File Explorer:
1. Go to `c:\ssrbss git\ssr-main\website-bundle\app\`
2. Select these folders:
   - `home`
   - `about-us`
   - `why-us`
   - `services`
   - `showcase`
   - `contact-us`
   - `admin`
   - `training`
   - `placements`
   - `development`
   - `api`
3. Copy and Paste them directly into:
   `C:\business ssr - Copy\app\`

> **Note:** Because your existing root `C:\business ssr - Copy\app\page.js` redirects directly to `/ssr-app`, copying `home` gives you the website at `http://localhost:3000/home` **without breaking or touching your `/ssr-app` redirect!**  
> If later you want the website at `http://localhost:3000/`, you can use `root-page-replacement/page.js` as your `app/page.js`.

---

### Step 2: (Optional) Update Navbar Link
If you want the top navigation bar to no longer show the **"App Download"** link:
- Copy `website-bundle\components\Navbar.jsx`
- Paste and replace `C:\business ssr - Copy\components\Navbar.jsx`

---

### 🛡️ What Was Excluded (Your App Remains Untouched)
- ❌ **No `app/app-download`**
- ❌ **No `app/ssr-app`** (your app files in `C:\business ssr - Copy\app\ssr-app` remain 100% safe and intact)
- ❌ **No `PwaRegister.jsx`**
- ❌ **No `sw.js` or `manifest.json` overrides**
- ❌ **No mobile hardware back-button interceptors on the website pages**

