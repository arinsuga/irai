# Flexcoz Deployment Context

## Development Environment (Current)

| Component | Setup |
|-----------|-------|
| OS | Windows 11 |
| Web Server | Laragon |
| authapi | Laravel 5.8, runs on Laragon Apache/Nginx |
| appapi | Laravel 5.8, runs on Laragon Apache/Nginx |
| appnextjs | Next.js 16, `npm run dev` (port 3000) |
| Database | MySQL (via Laragon) |
| PHP | ^7.1.3 (Laragon managed) |

### Local Domains (Dev)
- authapi: `http://authapi.localhost/`
- appapi: `http://appapi.localhost/`
- appnextjs: `http://localhost:3000/`

---

## Production Environment (Target)

| Component | Setup |
|-----------|-------|
| Hosting | Rumahweb (https://www.rumahweb.com/) |
| Server Type | cPanel shared hosting |
| Database | MySQL (via cPanel) |
| authapi | PHP Laravel on Apache/Nginx |
| appapi | PHP Laravel on Apache/Nginx |
| appnextjs | Static export OR custom Node server |

### Production API URLs (from .env.production)
- `NEXT_PUBLIC_AUTHAPIURL`: `https://authapi.hd-desk.com/`
- `NEXT_PUBLIC_APPAPIURL`: `https://dnbcostapi.hd-desk.com/`

---

## Key Deployment Considerations

### Laravel Apps (authapi & appapi)
- Set `APP_ENV=production` in `.env`
- Set `APP_DEBUG=false`
- Set `APP_URL` to production domain
- Run `php artisan config:cache`, `route:cache`, `view:cache`
- Set proper MySQL credentials for production DB
- Generate new `APP_KEY` and `JWT_SECRET` for production
- Upload via cPanel File Manager or Git deployment
- Set folder permissions: `storage/` and `bootstrap/cache/` writable
- Document root: point to `public/` folder

### Next.js Frontend (appnextjs)
- **Option A: Static Export** — `npm run build` generates `out/` folder, upload to cPanel
  - Dynamic routes limited by `generateStaticParams`
  - Simpler deployment, no Node process needed
- **Option B: Custom Node Server** — `node server.js` on cPanel
  - Requires Node.js support on hosting
  - `npm run customstart` or `npm run customwinstart`
  - Logs to `server_error.log`

### Database
- Export local MySQL DB via phpMyAdmin or mysqldump
- Import to production via cPanel phpMyAdmin
- Run migrations: `php artisan migrate`
- Run seeders: `php artisan db:seed`

### Next.js Build Output
- Static export to `out/` directory
- PWA service worker generated (`sw.js`, `workbox-*.js`)
- Unoptimized images (configured in next.config.mjs)
- Dynamic route params generated statically (e.g., `contracts/[id]` → `[{ id: '1' }]`)
