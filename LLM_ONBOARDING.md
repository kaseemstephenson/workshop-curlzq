# LLM ONBOARDING GUIDE - LSEO Pulse

> **Purpose**: This file helps AI assistants (Claude Code, Copilot, Gemini, etc.) quickly understand the LSEO Pulse project and become productive immediately.

---

## QUICK START (READ THIS FIRST)

### What is LSEO Pulse?
A **SaaS analytics platform** that tracks how AI search engines (ChatGPT, Gemini, Perplexity, Claude) discover and cite websites. Think "Google Analytics for AI visibility."

### Tech Stack at a Glance
- **Frontend**: Vanilla JavaScript (no frameworks), HTML5, CSS3, Chart.js
- **Backend**: Node.js + Express.js + MySQL (hosted on Heroku)
- **Hosting**: WordPress (used as URL router, not as traditional CMS)
- **Authentication**: Google OAuth
- **Payments**: Stripe
- **AI Features**: OpenAI GPT-4 for prompt forensics and content audits

### The "WordPress Injection" Architecture
This is **critical** to understand:

```
WordPress Page (e.g., /client-portal/pulse)
  ↓
Loads with Elementor Custom HTML widget containing full app HTML
  ↓
WP Code Snippets inject global scripts:
  - portal_shell.html → Hides WP UI, shows sidebar
  - access_guard.html → Validates user session
  - Add-ons → Inject features dynamically
  - pulse_fx.html → Applies animations
```

**Key Point**: WordPress is NOT rendering the app. It's just hosting HTML files that contain complete single-page applications. WP provides the URL and then gets hidden.

---

## CRITICAL FILES TO KNOW

### Core Application Files (Frontend)
| File | Purpose | When to Edit |
|------|---------|--------------|
| `ai-pulse-prod.html` | **Main analytics dashboard**. Renders charts, KPI cards, site switcher. Initializes `window.aiPulse` global object. | Adding dashboard features, changing data display, modifying charts |
| `portal_shell.html` | **Global sidebar navigation**. Runs on all `/client-portal/*` pages. Hides WP theme, shows navy sidebar. | Changing navigation, adding menu items, altering layout |
| `access_guard.html` | **Security bouncer**. Validates JWT-like token from localStorage. Redirects to login if invalid. | Changing auth logic, adding protected routes |
| `login_portal.html` | **Google OAuth login page**. Exchanges Google credential for backend session token. | Changing auth provider, modifying login flow |
| `hub_dashboard.html` | **App launcher grid**. Shows cards for Pulse, GEO Doctor, and future apps. | Adding new apps to the ecosystem |
| `billing.html` | **Subscription management**. Stripe checkout, plan display, usage tracking. | Changing pricing, adding plans, modifying limits |

### Add-On Files (Feature Plugins)
| File | Purpose | When to Edit |
|------|---------|--------------|
| `pulse_deep_dive.html` | Side panel with detailed page analytics (model breakdown, intent analysis). | Adding page-level metrics |
| `prompt-forensics.html` | GPT-4 powered prompt reverse engineering. Shows likely prompts that found a page. | Improving AI analysis, changing prompts |
| `geo_doctor.html` | GPT-4 content audit for Generative Engine Optimization. | Modifying audit criteria, changing report format |
| `pulse_geo.html` | Geographic distribution widget with top 5 countries. | Adding geo features, changing display |
| `live-stream.html` | Real-time traffic simulation with animations. | Changing visualizations |

### Backend Files
| File | Purpose | When to Edit |
|------|---------|--------------|
| `backend/routes/aipulse.js` | **All analytics endpoints**. Site CRUD, tracking ingestion, data aggregation. | Adding analytics features, changing queries |
| `backend/routes/pulse-auth.js` | Google OAuth verification, session creation. | Changing auth logic, adding providers |
| `backend/database/schema.sql` | Database schema for users, sites, tracking events. | Adding tables, changing structure |

---

## STATE MANAGEMENT

### Global Object: `window.aiPulse`
All core application state lives here:

```javascript
window.aiPulse = {
    baseURL: 'https://diyseoapi-69f00dabdd4f.herokuapp.com',
    user: { email, firstname, lastname, lk },
    sites: [...],           // Array of tracked sites
    currentSite: {...},     // Active site object
    currentData: {...},     // Analytics data for current site
    chartInstance: null,    // Chart.js instance

    // Methods
    init() { ... },
    loadSites() { ... },
    showDashboard(siteId) { ... },

    // Add-on namespaces (injected by feature files)
    deepDive: { ... },
    forensics: { ... },
    geo: { ... }
}
```

**Where it's initialized**: `ai-pulse-prod.html` (bottom of file)
**How add-ons access it**: Poll until available, then extend it

### LocalStorage Session Management
```javascript
// Format: "accesstoken|email|firstname|lastname|null|license_key"
localStorage.getItem('userdata_LSEO_PORTAL')
```

**Used by**: `access_guard.html`, `portal_shell.html`, all core pages

---

## API ENDPOINTS CHEAT SHEET

**Base URL**: `https://diyseoapi-69f00dabdd4f.herokuapp.com`

### Authentication
- `POST /api/pulse/google-auth` - Exchange Google token for session
  - Body: `{ credential: "..." }`
  - Returns: `{ success, accesstoken, email, firstname, lastname, lk }`

- `POST /api/pulse/verify-session` - Validate session
  - Body: `{ email, accesstoken }`
  - Returns: `{ valid: true/false }`

### Sites Management
- `GET /api/aipulse/sites/:email/:accesstoken` - Get user's sites
- `POST /api/aipulse/sites` - Add new site
  - Body: `{ email, accesstoken, domain }`
- `DELETE /api/aipulse/sites/:siteId/:email/:accesstoken` - Remove site

### Analytics Data
- `GET /api/aipulse/analytics/:siteId/:email/:accesstoken` - Get aggregated analytics
  - Returns: time series, model breakdown, top pages, geo data, intent classification

### AI Features
- `POST /api/aipulse/forensics` - Analyze page with GPT-4
  - Body: `{ url, email, accesstoken }`
  - Returns: `{ likely_prompts: [...], analysis: {...}, missing_topics: [...] }`

### Tracking (Used by WP Plugin)
- `POST /api/aipulse/track` - Receive tracking event
  - Body: `{ tracking_id, visitor_id, session_id, page_url, user_agent, event_data, ... }`

---

## CODING PATTERNS & CONVENTIONS

### CSS Naming
- **Prefix `ap-`** for AI Pulse components: `.ap-card`, `.ap-grid-dashboard`, `.ap-kpi-box`
- **Prefix `b-`** for billing: `.b-header`, `.b-plan-card`
- **Prefix `dd-`** for deep dive: `.dd-panel`, `.dd-backdrop`
- **Prefix `pf-`** for prompt forensics: `.pf-row`, `.pf-copy-btn`

### Color Variables
```css
--lseo-teal: #35A698    /* Primary brand */
--lseo-navy: #080B53    /* Secondary brand */
--lseo-gold: #F2C94C    /* Accent */
--gray-500: #64748b     /* Body text */
```

### AI Model Colors
```css
ChatGPT:    #10b981 (green)
Gemini:     #4E88D4 (blue)
Perplexity: #22b8cf (cyan)
Claude:     #da7756 (orange)
```

### Add-On Integration Pattern
Every add-on follows this structure:

```javascript
document.addEventListener('DOMContentLoaded', () => {
    // Wait for core app to initialize
    const checkApp = setInterval(() => {
        if (window.aiPulse && window.aiPulse.currentData) {
            clearInterval(checkApp);
            initMyFeature(); // Your initialization code
        }
    }, 500);
});
```

### API Call Pattern
```javascript
async function apiCall(endpoint, options = {}) {
    try {
        const res = await fetch(`${baseURL}${endpoint}`, {
            headers: { 'Content-Type': 'application/json', ...options.headers },
            ...options
        });
        const data = await res.json();
        if (data.success || data.valid) {
            return data;
        } else {
            console.error('API Error:', data.error);
            return null;
        }
    } catch (error) {
        console.error('Network Error:', error);
        return null;
    }
}
```

### Modal/Overlay Pattern
```html
<div class="xx-backdrop">
    <div class="xx-panel">
        <div class="xx-header">
            <h3>Title</h3>
            <button class="xx-close">×</button>
        </div>
        <div class="xx-body">
            <!-- Content -->
        </div>
    </div>
</div>
```

```javascript
// Show modal
document.querySelector('.xx-backdrop').classList.add('open');

// Hide modal
document.querySelector('.xx-backdrop').classList.remove('open');
```

---

## DEPLOYMENT WORKFLOW

### Frontend Deployment (WordPress)
1. **Edit HTML file locally** (e.g., `ai-pulse-prod.html`)
2. **Copy entire HTML content**
3. **Go to WordPress Admin** → Pages
4. **Find corresponding page** (e.g., "Client Portal - Pulse")
5. **Edit with Elementor**
6. **Find Custom HTML widget**
7. **Paste new code**
8. **Update page**

### Backend Deployment (Heroku)
1. **Edit route files** in `backend/routes/`
2. **Push to Heroku Git**:
   ```bash
   git add .
   git commit -m "Update API endpoints"
   git push heroku main
   ```
3. **Heroku auto-deploys** and restarts

### Global Script Updates (WP Code Snippets)
1. **Edit file** (e.g., `portal_shell.html`)
2. **Go to WordPress** → Code Snippets
3. **Find snippet** (e.g., "Pulse Portal Shell")
4. **Replace code**
5. **Save**

**Warning**: Global scripts affect ALL pages. Test carefully.

---

## COMMON DEVELOPMENT TASKS

### Task: Add a New Metric to Dashboard
1. **Backend** (`backend/routes/aipulse.js`):
   - Add SQL query to aggregate new metric
   - Include in response object from `/api/aipulse/analytics/:siteId/:email/:accesstoken`

2. **Frontend** (`ai-pulse-prod.html`):
   - Find `renderKPIs()` function
   - Add new KPI box with HTML template
   - Use data from `window.aiPulse.currentData.yourNewMetric`

3. **Styling**:
   - Add CSS in `<style>` block of `ai-pulse-prod.html`
   - Use `.ap-kpi-box` pattern for consistency

### Task: Create a New Add-On Feature
1. **Create new file**: `frontend/add-ons/my-feature.html`
2. **Structure**:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
       <style>
           .mf-widget { /* Your styles */ }
       </style>
   </head>
   <body>
       <script>
           document.addEventListener('DOMContentLoaded', () => {
               const checkApp = setInterval(() => {
                   if (window.aiPulse && window.aiPulse.currentData) {
                       clearInterval(checkApp);
                       initMyFeature();
                   }
               }, 500);
           });

           function initMyFeature() {
               window.aiPulse.myFeature = {
                   // Your feature logic
               };

               // Inject widget into grid
               const grid = document.querySelector('.ap-grid-dashboard');
               const widget = document.createElement('div');
               widget.className = 'mf-widget';
               widget.innerHTML = `<!-- Your HTML -->`;
               grid.appendChild(widget);
           }
       </script>
   </body>
   </html>
   ```

3. **Deploy to WordPress**:
   - Create new page or add to existing via WP Code Snippets
   - Add URL condition if needed

### Task: Add a New Protected Route
1. **Create WordPress page**:
   - Title: e.g., "Client Portal - My New Page"
   - Permalink: `/client-portal/my-page`

2. **Add Custom HTML widget** in Elementor:
   - Paste your full HTML application code

3. **Sidebar will auto-inject** (because URL contains `/client-portal/`)

4. **Auth will auto-check** (because `access_guard.html` runs globally)

5. **Add nav link** in `portal_shell.html`:
   ```html
   <a href="/client-portal/my-page" class="nav-link">
       <span>My Page</span>
   </a>
   ```

### Task: Modify Backend API Response
1. **Find route** in `backend/routes/aipulse.js` or `pulse-auth.js`
2. **Update query or logic**
3. **Change response object**:
   ```javascript
   res.json({
       success: true,
       yourNewField: value
   });
   ```
4. **Update frontend** to use new field:
   ```javascript
   const data = await apiCall('/endpoint');
   console.log(data.yourNewField);
   ```

---

## DEBUGGING TIPS

### Frontend Debugging
- **Check browser console** for errors
- **Inspect `window.aiPulse`** in DevTools:
  ```javascript
  window.aiPulse.currentData  // See analytics data
  window.aiPulse.sites        // See loaded sites
  ```
- **Check localStorage**:
  ```javascript
  localStorage.getItem('userdata_LSEO_PORTAL')
  ```

### Backend Debugging
- **Heroku logs**:
  ```bash
  heroku logs --tail --app diyseoapi
  ```
- **Test endpoints** with Postman/curl:
  ```bash
  curl -X POST https://diyseoapi-69f00dabdd4f.herokuapp.com/api/pulse/verify-session \
    -H "Content-Type: application/json" \
    -d '{"email":"test@example.com","accesstoken":"xyz"}'
  ```

### Common Issues
| Problem | Solution |
|---------|----------|
| "Access denied" redirect | Check localStorage token, verify in `/api/pulse/verify-session` |
| Chart not rendering | Check `window.aiPulse.currentData` exists, inspect Chart.js errors |
| Add-on not loading | Check `window.aiPulse` is initialized, verify setInterval polling |
| API 500 error | Check Heroku logs, verify DB connection |
| WordPress conflicts | Check for jQuery version conflicts, WP plugin interference |

---

## DESIGN SYSTEM

### Typography
- **Headings**: `font-family: 'Inter', system-ui, sans-serif`
- **Body**: `font-size: 15px`, `line-height: 1.6`
- **Monospace**: `'Fira Code', 'Courier New', monospace` (for metrics)

### Spacing
- **Grid gap**: `24px` (desktop), `16px` (mobile)
- **Card padding**: `24px`
- **Section margin**: `32px`

### Effects
- **Glassmorphism**:
  ```css
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255,255,255,0.1);
  ```

- **Shadows**:
  ```css
  box-shadow: 0 8px 32px rgba(0,0,0,0.1);
  ```

- **Animations**:
  ```css
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  ```

### Responsive Breakpoints
```css
@media (max-width: 768px) { /* Mobile */ }
@media (min-width: 769px) and (max-width: 1024px) { /* Tablet */ }
@media (min-width: 1025px) { /* Desktop */ }
```

---

## BUSINESS LOGIC

### Subscription Limits
- **Basic Plan** ($10/mo): 1 website
- **Unlimited Plan** ($49/mo): Unlimited websites
- **Free Trial**: 7 days (enforced on backend)

### Credit System
- **Default credits**: 5000 per user
- **GPT-4 operations**: Deduct 10 credits per analysis (forensics, GEO Doctor)
- **Low credit warning**: Show banner at <100 credits

### AI Model Detection
Bot detection via user-agent strings:
- **ChatGPT**: `"ChatGPT"`, `"GPTBot"`
- **Gemini**: `"Gemini"`, `"Google-Extended"`
- **Perplexity**: `"PerplexityBot"`
- **Claude**: `"Claude-Web"`, `"anthropic-ai"`

### Intent Classification
Automatic categorization based on URL patterns:
- **Transactional**: `/checkout`, `/cart`, `/buy`, `/pricing`
- **Navigational**: `/about`, `/contact`, `/home`
- **Informational**: `/blog`, `/guide`, `/how-to`, `/learn`
- **Commercial**: `/product`, `/services`, `/solutions`

---

## SECURITY NOTES

### Authentication Flow
1. User signs in with Google
2. Frontend receives Google credential token
3. Backend verifies with Google's OAuth API
4. Backend creates/updates user in `pulse_users` table
5. Backend generates `accesstoken` (UUID)
6. Frontend stores in localStorage
7. All API calls include `email` + `accesstoken` in URL or body
8. Backend validates on each request

### SQL Injection Prevention
All queries use parameterized statements:
```javascript
connection.query('SELECT * FROM users WHERE email = ?', [email], ...)
```

### XSS Prevention
- No `eval()` or `innerHTML` with user input
- Use `textContent` for user-generated data
- Sanitize URLs before display

---

## FILE SIZE WARNING

Each HTML file is **self-contained** (HTML + CSS + JS in one file). Typical sizes:
- `ai-pulse-prod.html`: ~25KB
- `prompt-forensics.html`: ~15KB
- `portal_shell.html`: ~18KB

**Why?** WordPress Custom HTML widgets require single-file uploads. Trade-off: Easy deployment vs. code organization.

---

## NEXT STEPS FOR NEW LLM

1. **Read this file completely** (you just did!)
2. **Open CODEBASE_MAP.md** for detailed file reference
3. **Check DEVELOPMENT_PATTERNS.md** for code style guide
4. **Review API_REFERENCE.md** for complete endpoint docs
5. **Scan FEATURE_CATALOG.md** to understand all features
6. **Use COMMON_TASKS.md** for step-by-step workflows

---

## QUICK REFERENCE

### Key Directories
```
Pulse/
├── frontend/              # All client-side apps
│   ├── *.html            # Core pages (dashboard, login, billing)
│   ├── add-ons/          # Feature plugins
│   └── resources/        # FX engine
├── backend/
│   ├── routes/           # API endpoints
│   └── database/         # Schema
└── *.md                  # Documentation (you are here)
```

### Key Globals
- `window.aiPulse` - Core app state
- `localStorage.getItem('userdata_LSEO_PORTAL')` - User session

### Key URLs
- **Production Frontend**: WordPress site (URL not in codebase)
- **Production Backend**: `https://diyseoapi-69f00dabdd4f.herokuapp.com`
- **Login Page**: `/client-portal/login`
- **Main Dashboard**: `/client-portal/pulse`

---

**Last Updated**: 2025-12-11
**Maintained By**: LSEO Development Team
**For Questions**: Check other .md files or ask the human developer
