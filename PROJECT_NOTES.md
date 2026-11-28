# PROJECT_NOTES.md

## Overview
- **Project**: "اگزو تک" — specialized Persian RTL (`dir="rtl"`, `lang="fa"`, Vazirmatn) hardware, gaming laptop & peripherals storefront ("سایت دوم"), inspired by Exo Gaming.
- **Role**: Public customer storefront paired with an external internal pricing system ("سایت اول") via protected server-to-server sync, plus a private admin banner manager.
- **Target Hosting**: Cloudflare Workers with Assets (`wrangler.json`) + Cloudflare D1 (`DB` -> `exo_tech_storefront_db`, ID `50d9b7bf-276f-4157-af56-080b509659dc`), zero R2 or credit-card-required dependencies.
- **Local Dev Simulation**: Express (`server.ts`, 5MB JSON limit for banner uploads) on port 3000 with Vite middleware and Node 22 `node:sqlite` (`LocalD1Database`) mirroring Cloudflare D1.

## Database Schema (`migrations/0001_init.sql`, `0002_hero_banners.sql`, `0003_admin_auth.sql`, `0004_default_banners.sql`, `0005_product_seo_and_media.sql`)
- `products`: Public columns (`id`, `slug`, `name`, `brand`, `category`, `image_url`, `gallery_images_json`, `specs_json`, `description`, `seo_title`, `seo_description`, `image_alt`, `price_toman`, `stock_status`, `warranty`, `is_featured`, `is_visible`, `updated_at`, `created_at`) + server-only/sync columns (`source_url`, `reference_price_toman`, `margin_percent`, `manual_price_lock`, `digikala_synced_at`).
- `product_images`: `id`, `product_id`, `mime_type` (`image/webp`), `data_base64`, `alt_text`, `sort_order`, `created_at` (indexed by `product_id`, `sort_order`, `created_at`).
- `sync_logs`: `id`, `synced_at`, `source_count`, `upserted_count`, `deleted_count`, `status`, `message`.
- `hero_banners` & `app_meta`: `hero_banners` (`id`, `title`, `image_url`, `target_type`, `target_value`, `sort_order`, `is_active`, `created_at`, `updated_at`) seeded once via `0004_default_banners.sql` with `app_meta.default_banners_seeded = '1'`.
- `admin_credentials` & `admin_sessions`: Salted PBKDF2-SHA256 admin auth, 5-failure lockout, and SHA-256 session tokens (`X-Admin-Session`).

## Backend & Cloudflare Worker (`server/`, `worker/index.ts`, `server.ts`)
- `server/db-types.ts` & `server/d1-local.ts`: Portable `D1DatabaseLike` interface; `LocalD1Database.applyMigration` tracks applied migrations in `d1_migrations` so `ALTER TABLE` runs once; `server/schema-compat.ts` ensures Phase 2 columns/tables on partial DBs.
- `server/auth.ts` & `server/admin-auth.ts`: Constant-time sync auth (`ADMIN_SYNC_TOKEN`) + DB-backed PBKDF2 admin auth & `verifyAdminAccess`.
- `server/catalog.ts`: Public catalog queries using `PUBLIC_PRODUCT_COLUMNS` (including `seo_title`, `seo_description`, `image_alt`, never leaking `source_url`, `reference_price_toman`, `margin_percent`, `manual_price_lock`), `is_visible = 1`, and optional `MEDIA_BASE_URL` prefixing.
- `server/media.ts`: Serves `GET /api/products/image/:id` (`Cache-Control: public, max-age=31536000, immutable`), handles `POST /api/admin/products/:id/upload-image` (WebP validation, <= 2MB, RIFF/WEBP magic check), `DELETE /api/admin/products/:id/images/:imageId`, and automatic orphan cleanup.
- `server/digikala.ts`: Single-product `POST /api/admin/products/:id/fetch-digikala` using Edge cookie-jar & redirect-aware `fetchDigikalaProductFromEdge` (`/product/v1/products/:id/` -> `/v2/product/:id/`, 2 rounds, 5 redirects, 4500ms timeout, 5m `cachedWorkerCookies`, `extractDkpId` with Persian/Arabic digit normalization), populates gallery/brand/specs/description/`digikala_synced_at`, fails safely without touching price/stock.
- `server/product-admin.ts`: Protected `GET /api/admin/products`, `GET /api/admin/products/:id`, `PATCH /api/admin/products/:id` (slug uniqueness validation, SEO, specs, gallery cleanup; never exposes `manual_price_lock` or alters price/stock).
- `server/banners.ts`: Public active banners + `totalCount` & `seeded` status, binary `/api/banners/image/:id`, and admin banner CRUD/reorder.
- `server/sync.ts`: Syncs catalog from Site 1, strips confidential fields, preserves SEO/Digikala columns and custom `/api/products/image/*` `image_url`, and cleans up `product_images` on product deletion.
- `server/api.ts`: Unified Web `Request -> Response` handler with CORS (`GET, POST, PUT, PATCH, DELETE, OPTIONS`).

## Frontend (`src/`)
- `index.html`, `src/index.css`: Pre-hydration `exo_theme` script (`localStorage`) applying `.dark` on `<html>`; Tailwind v4 `@custom-variant dark` + CSS variables for Soft Tinted Light (default) & Gaming Dark, `Vazirmatn`, `overflow-x: clip`.
- `src/types/catalog.ts`, `src/lib/format.ts`, `src/lib/image.ts`, `src/lib/categories.ts`, `src/lib/default-banners.ts`: Shared DTOs (`seo_title`, `seo_description`, `image_alt`), modular image resolver with `VITE_MEDIA_BASE_URL` / `MEDIA_BASE_URL` VPS portability + `referrerPolicy="no-referrer"`.
- `src/App.tsx`: SPA routing (`/`, `/product/:slug`, hidden `/aدmin` supporting percent-encoded URLs), `theme` state (`light` | `dark`) synced to `exo_theme`, and luxury dark `#141B29` featured-products showcase (`GET /api/catalog?featured=1&limit=4&sort=in_stock_first`) shown when `!hasActiveFilters`.
- `src/components/`: `Header.tsx` (`#111827` bar + Sun/Moon theme toggle), `HeroBannerSlider.tsx`, `AdminBannerManager.tsx` & `AdminProductManager.tsx` (themed with CSS vars), `FilterSidebar.tsx`, `SortToolbar.tsx`, `ProductCard.tsx` (`default` & `featuredDark`), `ProductImage.tsx` (`blendMode`), `ProductDetailPage.tsx` (zebra-striped specs, SEO meta), `Modals.tsx`, `States.tsx`, `Footer.tsx`.

## DESIGN SYSTEM
- **Direction & Mood**: Soft Tinted Light hardware storefront (default, zero eye-strain) paired with optional Gaming Dark Mode (`.dark`), anchored by `#111827` charcoal Header/Footer and a `#141B29` luxury dark Featured showcase on the homepage.
- **Typography**: `Vazirmatn` (Google Fonts) for display and body (`dir="rtl"`, `tabular-nums` for prices/specs).
- **Light Palette (`:root`)**: `--exo-canvas: #EDF1F5`, `--exo-surface: #FAFBFD`, `--exo-surface-2: #F1F5F9`, `--exo-image-bg: #F3F6FA`, `--exo-border: #DCE3EC`, `--exo-text-primary: #1E293B`, `--exo-text-body: #334155`, `--exo-text-muted: #64748B`, `--exo-accent: #059669` (hover `#047857`, soft `#ECFDF5`), `--exo-zebra-even: #F8FAFC`.
- **Dark Palette (`.dark`)**: `--exo-canvas: #0B0F17`, `--exo-surface: #131A26`, `--exo-surface-2: #1B2434`, `--exo-image-bg: #F8FAFC`, `--exo-border: #253145`, `--exo-text-primary: #F1F5F9`, `--exo-text-body: #CBD5E1`, `--exo-text-muted: #94A3B8`, `--exo-accent: #10B981`, `--exo-accent-glow: rgba(16, 185, 129, 0.14)`, `--exo-zebra-even: #172030`.
- **Shape, Shadows & Media**: `rounded-xl` / `rounded-2xl` cards; subtle depth (`0 2px 10px rgba(15, 23, 42, 0.04)` in light, `0 4px 18px rgba(0, 0, 0, 0.28)` in dark) with emerald hover border; Light stage uses `mix-blend-multiply` on `#F3F6FA`, while Dark & `featuredDark` cards use `#F8FAFC` padded rounded frames without `mix-blend-multiply`.
- **Motion**: Crisp `150ms–200ms` color/border/shadow transitions; respects `@media (prefers-reduced-motion: reduce)`.

## Verification Status
- Verified: `compile_applet`, `lint_applet` (`tsc --noEmit`), and `npx tsx --test src/lib/format.test.ts server/sync-and-api.test.ts` (15/15 passing).
