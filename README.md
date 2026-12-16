# PrintFlow — Matbaa & Dijital Baskı E-Ticaret Platformu

> Kullanıcıların ürün seçip, ölçü/malzeme girerek **anlık fiyat** aldığı, tasarımını yükleyip sipariş verebildiği bir dijital baskı e-ticaret sistemi.

Bu belge; projenin mimari kararlarını, klasör yapısını, veri modellerini ve dinamik fiyat hesaplama algoritmasının mantığını içerir. Adım adım geliştirme planı için **[setup_guide.md](./setup_guide.md)** dosyasına bakınız.

---

## 1. Proje Özeti & Vizyon

**Amaç:** Kullanıcıların banner, tabela, branda, katalog, kartvizit gibi baskı ürünlerini; genişlik/yükseklik, malzeme ve işçilik (kuşgözü, dikiş, laminasyon vb.) seçeneklerine göre **gerçek zamanlı fiyatlandırarak** sepete ekleyebildiği, kendi tasarım dosyalarını yükleyerek sipariş verebildiği bir platform kurmak.

**Referans / İlham Kaynağı:** [printingnewyork.com — Banner Printing NYC](https://www.printingnewyork.com/banner-printing-nyc/) sayfasındaki şu unsurlar kendi temamıza uyarlanacaktır:

| Referanstaki Unsur | Bizim Uyarlamamız |
|---|---|
| En/boy girip anlık m² fiyatı gösteren hesaplayıcı | `PriceCalculator` bileşeni — debounce'lu, canlı güncellenen sticky fiyat kutusu |
| Net, göz alıcı CTA butonları ("Get Instant Quote" vb.) | Tema renklerine bağlı, yüksek kontrastlı `Button` varyantları (`variant="cta"`) |
| Sürükle-bırak tasarım yükleme akışı | `FileDropzone` + ilerleme çubuğu + format/bleed doğrulaması |
| Teknik matbaa bilgilendirmesi (bleed, çözünürlük, format) | `TechnicalInfoAccordion` — her ürün detayında bleed (taşma payı), DPI, kabul edilen dosya formatları |

**Tasarım Felsefesi:** Güven veren, "profesyonel matbaa" hissi uyandıran; endüstriyel ama temiz bir arayüz. Yüksek kontrastlı CTA'lar, net teknik bilgilendirme, karmaşık olmayan bir hesaplayıcı akışı.

---

## 2. Teknoloji Yığını (Tech Stack)

| Katman | Teknoloji | Not |
|---|---|---|
| Frontend Framework | **Next.js 14+ (App Router)** | Server Components + Client Components hibrit kullanımı |
| Dil | **TypeScript** | `strict: true` |
| UI | **React 18**, **Tailwind CSS**, **Lucide React** (ikon), **Framer Motion** (mikro animasyonlar) |
| State Management | **Zustand** | Context API'ye göre daha az boilerplate, sepet/hesaplayıcı gibi sık güncellenen state'ler için performanslı. Küçük, izole state'lerde (tema, modal) Context yeterli olabilir |
| Backend / DB | **Supabase** (PostgreSQL + Auth + Storage) | İlk fazda `lib/mock-data` ile mock veri; ikinci fazda Supabase client'a plug-and-play geçiş |
| Dosya Depolama | **Supabase Storage** | Tasarım dosyaları (PDF, AI, PNG, JPG) |
| Ödeme | **Iyzico API (Sandbox)** | Checkout Form / Non-3D mock akışı, `lib/iyzico` katmanında soyutlanmış |
| Form Yönetimi | **React Hook Form + Zod** | Şema doğrulama, checkout formları için |
| Deployment | **Vercel** (frontend) + **Supabase Cloud** | |

> **Mimari Prensip:** Mock veri ↔ gerçek servis geçişi sorunsuz olsun diye tüm veri erişimi `lib/` altında **repository/adapter** deseniyle soyutlanır. Bileşenler asla doğrudan `fetch` veya mock diziye bağımlı olmaz; her zaman bir hook veya servis fonksiyonu üzerinden veri alır.

---

## 3. Klasör Yapısı (Folder Structure)

```
matbaa-eticaret/
├── .env.local.example
├── .eslintrc.json
├── .gitignore
├── next.config.mjs
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── README.md
├── setup_guide.md
│
├── public/
│   ├── images/
│   │   ├── products/
│   │   └── hero/
│   └── icons/
│
└── src/
    ├── app/
    │   ├── layout.tsx                     # Root layout (Navbar + Footer + Providers)
    │   ├── page.tsx                       # Ana sayfa
    │   ├── globals.css
    │   ├── sitemap.ts
    │   ├── robots.ts
    │   │
    │   ├── (marketing)/
    │   │   ├── hakkimizda/page.tsx
    │   │   └── iletisim/page.tsx
    │   │
    │   ├── urunler/
    │   │   ├── page.tsx                   # Ürün listeleme + filtreleme
    │   │   └── [slug]/
    │   │       ├── page.tsx               # Ürün detayı + Fiyat Hesaplayıcı
    │   │       └── loading.tsx
    │   │
    │   ├── sepet/
    │   │   └── page.tsx
    │   │
    │   ├── odeme/
    │   │   ├── page.tsx                   # Checkout adımları
    │   │   ├── basarili/page.tsx
    │   │   └── basarisiz/page.tsx
    │   │
    │   ├── hesabim/
    │   │   ├── page.tsx
    │   │   └── siparislerim/page.tsx
    │   │
    │   ├── giris/page.tsx
    │   ├── kayit/page.tsx
    │   │
    │   └── api/
    │       ├── fiyat-hesapla/route.ts     # (opsiyonel) sunucu taraflı fiyat doğrulama
    │       ├── upload/route.ts            # Supabase Storage'a dosya yükleme
    │       ├── siparis/route.ts           # Sipariş oluşturma
    │       └── odeme/
    │           ├── baslat/route.ts        # Iyzico checkout form init
    │           └── webhook/route.ts       # Iyzico callback
    │
    ├── components/
    │   ├── ui/                            # Temel, ürün-bağımsız bileşenler
    │   │   ├── Button.tsx
    │   │   ├── Input.tsx
    │   │   ├── Select.tsx
    │   │   ├── Card.tsx
    │   │   ├── Modal.tsx
    │   │   ├── Badge.tsx
    │   │   ├── Tabs.tsx
    │   │   ├── Accordion.tsx
    │   │   └── Spinner.tsx
    │   │
    │   ├── layout/
    │   │   ├── Navbar.tsx
    │   │   ├── Footer.tsx
    │   │   ├── MobileMenu.tsx
    │   │   └── CartDrawer.tsx
    │   │
    │   ├── calculator/                    # ★ DİNAMİK FİYAT HESAPLAYICI ★
    │   │   ├── PriceCalculator.tsx        # Ana orkestratör (state'leri toplar)
    │   │   ├── SizeSelector.tsx           # En / Boy input (cm)
    │   │   ├── MaterialSelector.tsx       # Malzeme kartları/seçici
    │   │   ├── FinishingOptions.tsx       # Kuşgözü, dikiş, laminasyon checkbox'ları
    │   │   ├── QuantityStepper.tsx        # Adet +/-
    │   │   ├── PriceSummaryBox.tsx        # Sticky, canlı güncellenen fiyat özeti
    │   │   └── CalculatorSkeleton.tsx     # Yüklenme iskeleti
    │   │
    │   ├── upload/                        # Tasarım Dosyası Yükleme
    │   │   ├── FileDropzone.tsx
    │   │   ├── FilePreviewCard.tsx
    │   │   ├── UploadProgressBar.tsx
    │   │   └── DesignGuidelinesModal.tsx  # Bleed / format bilgilendirme modalı
    │   │
    │   ├── cart/
    │   │   ├── CartItemRow.tsx
    │   │   ├── CartSummary.tsx
    │   │   └── EmptyCartState.tsx
    │   │
    │   ├── checkout/
    │   │   ├── CheckoutSteps.tsx
    │   │   ├── ShippingForm.tsx
    │   │   ├── PaymentForm.tsx            # Iyzico mock/sandbox arayüzü
    │   │   └── OrderReview.tsx
    │   │
    │   └── product/
    │       ├── ProductCard.tsx
    │       ├── ProductGrid.tsx
    │       ├── ProductGallery.tsx
    │       └── TechnicalInfoAccordion.tsx # Bleed / DPI / format bilgisi
    │
    ├── store/                             # Zustand store'ları
    │   ├── useCartStore.ts
    │   └── useCalculatorStore.ts
    │
    ├── hooks/
    │   ├── usePriceCalculator.ts          # priceEngine'i state'e bağlayan hook
    │   ├── useFileUpload.ts
    │   ├── useDebounce.ts
    │   └── useLocalStorage.ts
    │
    ├── lib/
    │   ├── supabase/
    │   │   ├── client.ts                  # Browser client
    │   │   ├── server.ts                  # Server component / route handler client
    │   │   └── storage.ts                 # Dosya yükleme yardımcıları
    │   ├── iyzico/
    │   │   └── client.ts                  # Iyzico SDK/istek soyutlaması
    │   └── mock-data/
    │       ├── products.ts
    │       └── materials.ts
    │
    ├── utils/
    │   ├── priceEngine.ts                 # ★ ÇEKİRDEK FİYAT MOTORU (bkz. Bölüm 5) ★
    │   ├── formatCurrency.ts
    │   ├── validators.ts                  # Zod şemaları
    │   └── slugify.ts
    │
    ├── types/
    │   ├── product.ts
    │   ├── calculator.ts
    │   ├── cart.ts
    │   ├── order.ts
    │   └── index.ts                       # Barrel export
    │
    └── constants/
        ├── materials.ts
        ├── finishingOptions.ts
        └── routes.ts
```

### Neden Hesaplayıcı Bu Kadar Parçalı?

`calculator/` klasörü kasıtlı olarak küçük, tek sorumluluğa sahip bileşenlere bölünmüştür:

- **`PriceCalculator.tsx`** hiçbir hesaplama yapmaz — sadece alt bileşenleri düzenler ve `usePriceCalculator` hook'unu çağırır.
- **`SizeSelector`, `MaterialSelector`, `FinishingOptions`, `QuantityStepper`** yalnızca kullanıcı girdisini toplar, dışarıya `onChange` ile bildirir. Kendi içlerinde fiyat mantığı **yoktur**.
- **`PriceSummaryBox`** yalnızca `PriceBreakdown` nesnesini görselleştirir.
- Gerçek matematik tamamen `utils/priceEngine.ts` içindedir — bu sayede hesaplama mantığı **test edilebilir, bileşenlerden bağımsız, yeniden kullanılabilir** olur (örn. sunucu tarafında sipariş onaylanırken de aynı fonksiyon çağrılabilir).

---

## 4. Veri Modelleri (TypeScript Types)

### `types/product.ts`

```typescript
export type ProductCategory =
  | "banner"
  | "tabela"
  | "branda"
  | "roll-up"
  | "katalog"
  | "kartvizit"
  | "sticker";

export interface TechnicalSpecs {
  bleedMm: number;              // taşma payı (mm)
  minResolutionDpi: number;     // min. çözünürlük
  colorProfile: "CMYK" | "RGB";
  acceptedFileFormats: string[]; // ["pdf", "ai", "png", "jpg"]
  maxFileSizeMb: number;
}

export interface Product {
  id: string;
  slug: string;
  name: string;
  category: ProductCategory;
  shortDescription: string;
  description: string;
  basePricePerSqm: number;        // taban m² fiyatı (TL)
  minWidthCm: number;
  maxWidthCm: number;
  minHeightCm: number;
  maxHeightCm: number;
  minBillableAreaSqm?: number;    // minimum faturalanabilir alan (opsiyonel)
  defaultMaterialId: string;
  availableMaterialIds: string[];
  availableFinishingIds: string[];
  images: string[];
  technicalSpecs: TechnicalSpecs;
  isActive: boolean;
  createdAt: string;
  updatedAt: string;
}
```

### `types/calculator.ts`

```typescript
export interface Material {
  id: string;
  name: string;
  multiplier: number;             // Product.basePricePerSqm'i çarpan katsayı
  description?: string;
  thumbnailUrl?: string;
}

export type FinishingPricingType =
  | "flat"          // sabit ücret
  | "per_unit"      // adet başına
  | "per_meter"     // çevre uzunluğu (metre) başına
  | "per_interval";  // her X cm'de bir (örn. kuşgözü)

export interface FinishingOption {
  id: string;
  name: string;
  type: "eyelet" | "hem" | "lamination" | "welding" | "pole_pocket";
  pricingType: FinishingPricingType;
  price: number;
  intervalCm?: number;            // pricingType: "per_interval" ise zorunlu
  description?: string;
}

export interface CalculatorOptions {
  productId: string;
  widthCm: number;
  heightCm: number;
  materialId: string;
  quantity: number;
  finishingOptionIds: string[];
}

export interface FinishingCostLine {
  optionId: string;
  label: string;
  cost: number;
}

export interface PriceBreakdown {
  areaSqm: number;                // faturalanan alan (min. alan uygulanmış hali)
  materialUnitPrice: number;      // TL/m²
  materialCost: number;
  finishingCosts: FinishingCostLine[];
  finishingTotal: number;
  unitSubtotal: number;           // 1 adet için ara toplam
  quantityDiscountRate: number;   // 0 - 1 arası
  unitPrice: number;              // indirim uygulanmış birim fiyat
  quantity: number;
  totalPrice: number;
  currency: "TRY";
}
```

### `types/cart.ts`

```typescript
import { CalculatorOptions, PriceBreakdown } from "./calculator";

export interface UploadedDesignFile {
  id: string;
  fileName: string;
  fileUrl: string;
  fileSizeBytes: number;
  mimeType: string;
  thumbnailUrl?: string;
  uploadedAt: string;
}

export interface CartItem {
  id: string;                     // uuid, sepet satırı kimliği
  productId: string;
  productName: string;
  productSlug: string;
  productImage: string;
  options: CalculatorOptions;
  priceBreakdown: PriceBreakdown;
  designFile?: UploadedDesignFile;
  customerNote?: string;
  addedAt: string;
}

export interface Cart {
  items: CartItem[];
  itemCount: number;
  subtotal: number;
}
```

### `types/order.ts`

```typescript
import { CartItem } from "./cart";

export interface Address {
  fullName: string;
  phone: string;
  addressLine1: string;
  addressLine2?: string;
  city: string;
  district: string;
  postalCode: string;
  country: string;
}

export type PaymentStatus = "pending" | "paid" | "failed" | "refunded";
export type OrderStatus =
  | "received"
  | "in_production"
  | "shipped"
  | "delivered"
  | "cancelled";

export interface Order {
  id: string;
  orderNumber: string;            // insan-okur formatı, örn. "PF-2026-00042"
  userId: string | null;          // misafir siparişinde null
  items: CartItem[];
  customer: {
    fullName: string;
    email: string;
    phone: string;
  };
  shippingAddress: Address;
  billingAddress?: Address;
  paymentMethod: "iyzico_card";
  paymentStatus: PaymentStatus;
  orderStatus: OrderStatus;
  subtotal: number;
  shippingCost: number;
  taxAmount: number;
  totalAmount: number;
  createdAt: string;
  updatedAt: string;
}
```

---

## 5. Dinamik Fiyat Hesaplama Algoritması

### 5.1 Girdi → Çıktı Şeması

```
Girdi:  widthCm, heightCm, materialId, quantity, finishingOptionIds[]
Çıktı:  PriceBreakdown  (bkz. types/calculator.ts)
```

### 5.2 Mantıksal Akış

1. **Alan hesabı:** cm cinsinden en/boy, m²'ye çevrilir → `(width/100) * (height/100)`.
2. **Minimum faturalanabilir alan kontrolü:** Matbaacılıkta çok küçük ürünlerde bile kesim/hazırlık maliyeti sabit olduğundan, gerçek alan varsa da en az `minBillableAreaSqm` (örn. 0.25 m²) üzerinden fiyatlandırma yapılır.
3. **Malzeme birim fiyatı:** `Product.basePricePerSqm * Material.multiplier`.
4. **Malzeme maliyeti:** `effectiveArea * materialUnitPrice`.
5. **İşçilik/ekstra maliyetler:** Her seçili `FinishingOption`, kendi `pricingType`'ına göre hesaplanır (aşağıdaki pseudocode'da detaylı).
6. **Birim ara toplam:** `materialCost + finishingTotal`.
7. **Adet bazlı kademeli indirim (opsiyonel iş kuralı):** Örn. 10+ adette %5, 50+ adette %10 indirim.
8. **Toplam fiyat:** `unitPriceAfterDiscount * quantity`.

### 5.3 Pseudocode

```
function calculatePrice(options, product, material, selectedFinishingOptions):

    // 1) Alan hesabı
    areaSqm = (options.widthCm / 100) * (options.heightCm / 100)

    // 2) Minimum alan kuralı
    effectiveArea = max(areaSqm, product.minBillableAreaSqm ?? 0)

    // 3-4) Malzeme maliyeti
    materialUnitPrice = product.basePricePerSqm * material.multiplier
    materialCost = effectiveArea * materialUnitPrice

    // 5) İşçilik maliyetleri
    finishingCosts = []
    perimeterCm = 2 * (options.widthCm + options.heightCm)

    for option in selectedFinishingOptions:
        switch option.pricingType:

            case "flat":
                cost = option.price

            case "per_unit":
                cost = option.price * options.quantity

            case "per_meter":
                perimeterM = perimeterCm / 100
                cost = option.price * perimeterM

            case "per_interval":
                // Örnek: her 50 cm çevrede bir kuşgözü
                count = ceil(perimeterCm / option.intervalCm)
                cost = count * option.price

        finishingCosts.push({ optionId: option.id, label: option.name, cost })

    finishingTotal = sum(finishingCosts.map(c => c.cost))

    // 6) Birim ara toplam
    unitSubtotal = materialCost + finishingTotal

    // 7) Adet indirimi
    discountRate = getQuantityDiscountRate(options.quantity)
    // örn: quantity >= 50 -> 0.10 | quantity >= 10 -> 0.05 | aksi -> 0

    unitPrice = unitSubtotal * (1 - discountRate)

    // 8) Toplam
    totalPrice = unitPrice * options.quantity

    return {
        areaSqm: effectiveArea,
        materialUnitPrice,
        materialCost,
        finishingCosts,
        finishingTotal,
        unitSubtotal,
        quantityDiscountRate: discountRate,
        unitPrice,
        quantity: options.quantity,
        totalPrice,
        currency: "TRY"
    }
```

### 5.4 Örnek Senaryo (Banner, Referans Siteye Benzer)

- Ürün: Vinil Banner, `basePricePerSqm = 150 TL`
- Malzeme: "13oz Vinil", `multiplier = 1.2` → birim fiyat = 180 TL/m²
- Ölçü: 200 cm x 100 cm → alan = 2 m²
- Malzeme maliyeti: `2 * 180 = 360 TL`
- İşçilik: Kuşgözü, `pricingType: per_interval`, `intervalCm: 50`, `price: 5 TL`
  - Çevre = `2*(200+100) = 600 cm` → `600/50 = 12` kuşgözü → `12 * 5 = 60 TL`
- Birim ara toplam: `360 + 60 = 420 TL`
- Adet: 3 → indirim yok (`< 10`) → `unitPrice = 420 TL`
- **Toplam: `420 * 3 = 1.260 TL`**

### 5.5 Önemli Uygulama Notları

- Hesaplama fonksiyonu **saf (pure)** olmalı — yan etkisiz, aynı girdi her zaman aynı çıktıyı vermeli. Bu, hem `usePriceCalculator` hook'unda hem de gerekirse sunucu tarafında (`api/fiyat-hesapla/route.ts`) sipariş onayı öncesi **çift doğrulama** için aynı fonksiyonun kullanılmasını sağlar (fiyat manipülasyonunu önler).
- Kullanıcı en/boy alanına yazarken her tuş vuruşunda yeniden hesaplama yapmamak için `useDebounce` (250-400ms) kullanılır.
- Malzeme/işçilik seçimleri değiştiğinde debounce gerekmez, anında hesaplanabilir (metin girişi değil, tıklama bazlı).

---

## 6. Sprint Yol Haritası (Özet)

Detaylı, dosya bazlı kırılım için **[setup_guide.md](./setup_guide.md)** dosyasına bakınız.

| Sprint | Odak | Ana Çıktı |
|---|---|---|
| **1** | Temel Kurulum, Klasör Yapısı, Tema, Layout | Navbar/Footer, UI kütüphanesi, ana sayfa, ürün listeleme |
| **2** | Dinamik Fiyat Hesaplayıcı | `priceEngine.ts`, hesaplayıcı bileşenleri, ürün detay sayfası |
| **3** | Dosya Yükleme & Sepet | `FileDropzone`, Supabase Storage entegrasyonu, `useCartStore` |
| **4** | Ödeme & Yayına Hazırlık | Checkout akışı, Iyzico sandbox, sipariş özeti, SEO, deployment |

---

## 7. Genel Mimari Prensipler

1. **Ayrıştırılmış hesaplama mantığı:** UI bileşenleri asla fiyat hesaplamaz; her zaman `priceEngine.ts` çağrılır.
2. **Adapter deseni ile veri erişimi:** `lib/mock-data` ↔ `lib/supabase` arasında geçiş, bileşen kodunu değiştirmeden yapılabilmeli.
3. **Server/Client Component ayrımı:** Statik ürün verisi çeken sayfalar (`urunler/page.tsx`) Server Component; state tutan hesaplayıcı ve sepet bileşenleri `"use client"`.
4. **Tip güvenliği uçtan uca:** `types/` altındaki arayüzler hem frontend state'te hem API route'larında hem de (ileride) Supabase şemasında birebir kullanılır.
5. **Progressive enhancement:** İlk fazda mock veri + local state ile tam işlevsel bir demo; ikinci fazda Supabase/Iyzico gerçek entegrasyonu — kod değişikliği minimum düzeyde.
