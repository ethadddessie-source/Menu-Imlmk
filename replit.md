# AL-RISALA Restoran Menüsü

Restoran için dijital menü, garson paneli ve admin yönetim sistemi.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — API sunucusunu çalıştır (port 8080)
- `pnpm --filter @workspace/restoran-menu run dev` — Frontend'i çalıştır (port 24236)
- `pnpm run typecheck` — Tüm paketlerde tip kontrolü
- `pnpm run build` — Tüm paketleri derle

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- Frontend: React + Vite + Tailwind CSS + shadcn/ui
- Animasyon: Framer Motion
- Yönlendirme: Wouter
- Veri yönetimi: TanStack Query
- Depolama: In-memory store (isteğe bağlı Supabase ile kalıcı hale getirilebilir)
- Resim yükleme: Multer (yerel `/public/images/`) + isteğe bağlı Supabase Storage

## Where things live

- `artifacts/restoran-menu/src/pages/menu.tsx` — Müşteri menü sayfası (masa bazlı QR erişim)
- `artifacts/restoran-menu/src/pages/admin.tsx` — Admin paneli (menü/masa/QR yönetimi)
- `artifacts/restoran-menu/src/pages/waiter.tsx` — Garson paneli (siparişler & masa çağrıları)
- `artifacts/restoran-menu/src/lib/initial-data.ts` — Varsayılan menü & kategori verileri
- `artifacts/api-server/src/routes/store.ts` — In-memory veri deposu & tipler
- `artifacts/api-server/src/routes/` — Tüm API rotaları (menu, orders, tables, reviews...)
- `artifacts/api-server/src/lib/supabase.ts` — Supabase bağlantısı (SUPABASE_URL & SUPABASE_SERVICE_ROLE_KEY env ile etkinleşir)

## Architecture decisions

- **In-memory store**: Supabase yapılandırılmamışsa veriler bellekte tutulur; uygulama her zaman çalışır
- **Supabase opsiyonel**: SUPABASE_URL ve SUPABASE_SERVICE_ROLE_KEY env değişkenleri tanımlanırsa veriler kalıcı olur
- **QR bazlı masa sistemi**: `/masa/:tableId` URL'siyle her masa kendine özgü QR kodu alır
- **Çok dilli**: İngilizce (en) ve Amharca (am) desteği
- **Token tabanlı auth**: Admin/garson için basit Bearer token (`store.ts`'de değiştirilebilir)

## Product

- **Müşteri Menüsü** — QR kod ile masa başında erişim, sepet, sipariş gönderme, inceleme
- **Garson Paneli** — Anlık sipariş takibi, masa çağrıları, sipariş durumu güncelleme
- **Admin Paneli** — Menü CRUD, kategori yönetimi, masa ekleme/QR üretme, fotoğraf yükleme, istatistikler

## User preferences

_Kullanıcı talepleri geldikçe buraya eklenir._

## Gotchas

- `lib/db.ts` (api-server) Supabase'e bağlıdır; bağlantı yoksa sessizce in-memory'ye düşer
- `data/reviews.json` dosyasına diskten yüklenen değerlendirmeler kaydedilir
- Admin PIN varsayılanı `1234` — `store.ts` içinde veya settings API üzerinden değiştirilebilir
- Waiter PIN varsayılanı `1234`
- `@workspace/api-zod` ve `@workspace/db` bağımlılıkları api-server'da KULLANILMAZ; Supabase kullanılıyor

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
