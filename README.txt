╔══════════════════════════════════════════════════════════════╗
║   SmartPark – College Parking PWA + QR + Cloud Deploy        ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  WHAT'S INCLUDED                                             ║
║  ─────────────────────────────────────────────────────────  ║
║  server.py          Flask backend (all features)             ║
║  templates/         HTML pages served by Flask               ║
║    index.html       Main PWA app                             ║
║    qr.html          QR code sharing page                     ║
║  static/            Static assets                            ║
║    sw.js            Service worker (PWA offline)             ║
║    icons/           App icons (auto-generated)               ║
║  requirements.txt   Python packages                          ║
║  Procfile           For Render/Heroku deployment             ║
║  render.yaml        One-click Render deploy config           ║
║                                                              ║
╠══════════════════════════════════════════════════════════════╣
║  OPTION A: RUN LOCALLY (college WiFi only)                   ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  1. pip install -r requirements.txt                          ║
║  2. Edit server.py → set COLLEGE_NAME, ADMIN_EMAIL, etc.     ║
║  3. python server.py                                         ║
║  4. CMD shows: http://192.168.x.x:5000  +  QR code          ║
║  5. Share URL or QR with students on same WiFi               ║
║                                                              ║
╠══════════════════════════════════════════════════════════════╣
║  OPTION B: DEPLOY TO RENDER.COM (free, public internet)      ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  Step 1 – Create GitHub repository                           ║
║    a. Go to github.com → New repository                      ║
║    b. Name it: smartpark                                     ║
║    c. Upload ALL files from this folder                      ║
║                                                              ║
║  Step 2 – Deploy on Render                                   ║
║    a. Go to render.com → Sign up (free)                      ║
║    b. Click "New" → "Web Service"                            ║
║    c. Connect your GitHub repo                               ║
║    d. Settings:                                              ║
║         Name:          smartpark-college                     ║
║         Runtime:       Python 3                              ║
║         Build Command: pip install -r requirements.txt       ║
║         Start Command: gunicorn server:app --bind            ║
║                        0.0.0.0:$PORT --workers 2             ║
║    e. Add Environment Variables:                             ║
║         COLLEGE_NAME   = Your College Name                   ║
║         ADMIN_EMAIL    = admin@yourcollege.edu               ║
║         ADMIN_PASSWORD = YourStrongPassword                  ║
║         SECRET_KEY     = (any random 32 chars)               ║
║         SMTP_FROM      = yourgmail@gmail.com                 ║
║         SMTP_PASS      = xxxx xxxx xxxx xxxx                 ║
║         ALERTS_ON      = true                                ║
║         HTTPS          = true                                ║
║    f. Click "Create Web Service"                             ║
║    g. Wait ~3 minutes → you get a PUBLIC URL like:           ║
║         https://smartpark-college.onrender.com               ║
║                                                              ║
║  Step 3 – Set PUBLIC_URL environment variable                ║
║    In Render dashboard → Environment → Add:                  ║
║         PUBLIC_URL = https://smartpark-college.onrender.com  ║
║    Then redeploy (click "Manual Deploy")                     ║
║                                                              ║
║  Step 4 – Get your QR Code                                   ║
║    Visit: https://smartpark-college.onrender.com/qr          ║
║    Print it and paste it in the parking area!                ║
║                                                              ║
╠══════════════════════════════════════════════════════════════╣
║  OPTION C: DEPLOY TO RAILWAY (alternative free option)       ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  1. Go to railway.app → New Project → Deploy from GitHub     ║
║  2. Add same environment variables as Render                 ║
║  3. Railway auto-detects Procfile and deploys                ║
║                                                              ║
╠══════════════════════════════════════════════════════════════╣
║  PWA FEATURES                                                ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  ✅ "Add to Home Screen" prompt on Android & iOS             ║
║  ✅ Installs like a real app with icon + name                 ║
║  ✅ Works offline (cached pages via service worker)          ║
║  ✅ QR code page at /qr (shareable + downloadable)           ║
║  ✅ SEO: title, description, og:tags, schema.org             ║
║  ✅ Web App Manifest with all icon sizes                     ║
║  ✅ Shortcuts: Book Slot, My Bookings                        ║
║  ✅ Push notification ready (future)                         ║
║                                                              ║
╠══════════════════════════════════════════════════════════════╣
║  AFTER DEPLOYMENT – HOW TO SHARE                             ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  1. Visit YOUR_URL/qr → Download the QR image                ║
║  2. Print and paste in:                                      ║
║       • Parking area entrance                                ║
║       • College notice board                                 ║
║       • WhatsApp groups                                      ║
║  3. Students scan → browser opens → tap "Add to Home Screen" ║
║  4. App icon appears on their phone!                         ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
