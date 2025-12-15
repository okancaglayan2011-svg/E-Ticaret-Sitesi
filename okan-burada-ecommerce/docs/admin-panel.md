# Admin Panel ve Yönetim Sistemi

## 1. Admin Panel Genel Yapısı

### Dashboard Ana Ekran
- **Günlük Satış Özeti**: Grafik ve rakamlar
- **Aktif Sipariş Sayısı**: Bekleyen, hazırlanan, kargoda
- **Stok Uyarıları**: Tükenmek üzere olan ürünler
- **Müşteri Aktivitesi**: Online kullanıcı sayısı, yeni kayıtlar
- **Performans Metrikleri**: Sayfa yükleme hızı, conversion rate

### Navigasyon Menüsü
```
Admin Panel/
├── Dashboard
├── Ürün Yönetimi/
│   ├── Ürün Listesi
│   ├── Yeni Ürün Ekle
│   ├── Kategoriler
│   ├── Markalar
│   └── Stok Yönetimi
├── Sipariş Yönetimi/
│   ├── Tüm Siparişler
│   ├── Bekleyen Siparişler
│   ├── İptal/İade
│   └── Kargo Takibi
├── Müşteri Yönetimi/
│   ├── Müşteri Listesi
│   ├── Müşteri Segmentleri
│   └── Destek Talepleri
├── Kampanya Yönetimi/
│   ├── İndirim Kuponları
│   ├── Flash Sale
│   └── E-posta Kampanyaları
├── Raporlar/
│   ├── Satış Raporları
│   ├── Ürün Performansı
│   └── Müşteri Analizi
└── Ayarlar/
    ├── Site Ayarları
    ├── Ödeme Yöntemleri
    └── Kullanıcı Yetkileri
```

## 2. Ürün Yönetimi Detayları

### Ürün Ekleme/Düzenleme Formu
```javascript
// Ürün bilgileri
{
  name: "iPhone 15 Pro",
  description: "Detaylı ürün açıklaması",
  category: "Elektronik > Telefonlar > iPhone",
  brand: "Apple",
  sku: "IPH15PRO-256-TIT",
  
  // Fiyat bilgileri
  price: 45999,
  comparePrice: 49999, // İndirim öncesi fiyat
  costPrice: 38000, // Maliyet fiyatı
  
  // Stok bilgileri
  inventory: {
    trackQuantity: true,
    quantity: 50,
    lowStockThreshold: 5
  },
  
  // Varyantlar
  variants: [
    {
      color: "Titanyum",
      storage: "256GB",
      price: 45999,
      sku: "IPH15PRO-256-TIT",
      inventory: 20
    }
  ],
  
  // SEO
  seo: {
    title: "iPhone 15 Pro 256GB Titanyum - Okan Burada",
    description: "iPhone 15 Pro en uygun fiyatla...",
    keywords: ["iphone", "apple", "telefon"]
  },
  
  // Görseller
  images: [
    "product-image-1.jpg",
    "product-image-2.jpg"
  ],
  
  // Durum
  status: "active", // active, draft, archived
  featured: true,
  publishDate: "2024-01-15"
}
```

### Toplu Ürün İşlemleri
- **Excel Import/Export**: Toplu ürün yükleme
- **Toplu Fiyat Güncelleme**: Kategori bazlı fiyat değişikliği
- **Toplu Stok Güncelleme**: CSV ile stok güncelleme
- **Toplu Durum Değişikliği**: Seçili ürünleri aktif/pasif yapma

## 3. Sipariş Yönetimi

### Sipariş Detay Ekranı
```javascript
// Sipariş bilgileri
{
  orderNumber: "OB-2024-001234",
  status: "processing", // pending, processing, shipped, delivered, cancelled
  customer: {
    name: "Ahmet Yılmaz",
    email: "ahmet@email.com",
    phone: "+90 555 123 4567"
  },
  
  // Ürünler
  items: [
    {
      productId: "prod_123",
      name: "iPhone 15 Pro",
      variant: "256GB Titanyum",
      quantity: 1,
      price: 45999,
      total: 45999
    }
  ],
  
  // Adres bilgileri
  shippingAddress: {
    name: "Ahmet Yılmaz",
    address: "Atatürk Cad. No:123",
    city: "İstanbul",
    district: "Kadıköy",
    postalCode: "34710"
  },
  
  // Ödeme bilgileri
  payment: {
    method: "credit_card",
    status: "paid",
    amount: 45999,
    transactionId: "tx_abc123"
  },
  
  // Kargo bilgileri
  shipping: {
    method: "express",
    cost: 0, // Ücretsiz kargo
    trackingNumber: "1234567890",
    estimatedDelivery: "2024-01-18"
  }
}
```

### Sipariş Durum Yönetimi
- **Otomatik Durum Güncellemeleri**: Ödeme onayı, kargo çıkışı
- **Manuel Durum Değişikliği**: Admin müdahalesi
- **Müşteri Bildirimleri**: E-posta/SMS otomasyonu
- **Kargo Entegrasyonu**: Aras, Yurtiçi, PTT API'leri

## 4. Kampanya ve İndirim Yönetimi

### Kupon Sistemi
```javascript
// Kupon tanımı
{
  code: "HOSGELDIN20",
  type: "percentage", // percentage, fixed_amount, free_shipping
  value: 20, // %20 indirim
  
  // Kullanım koşulları
  conditions: {
    minimumAmount: 100, // Minimum sepet tutarı
    maximumDiscount: 50, // Maksimum indirim tutarı
    categories: ["elektronik"], // Geçerli kategoriler
    firstTimeCustomer: true, // Sadece yeni müşteriler
    usageLimit: 1000, // Toplam kullanım limiti
    usageLimitPerCustomer: 1 // Müşteri başına kullanım
  },
  
  // Geçerlilik
  startDate: "2024-01-01",
  endDate: "2024-01-31",
  status: "active"
}
```

### Flash Sale Yönetimi
- **Zamanlı İndirimler**: Başlangıç/bitiş tarihi
- **Stok Limiti**: Sınırlı adet kampanyalar
- **Geri Sayım Timer**: Müşteri tarafında görünen sayaç
- **Otomatik Aktivasyon**: Belirli saatte başlama

## 5. Analitik ve Raporlama

### Satış Raporları
- **Günlük/Haftalık/Aylık Satış**: Grafik ve tablo
- **Kategori Bazlı Performans**: En çok satan kategoriler
- **Ürün Bazlı Analiz**: Best seller ürünler
- **Coğrafi Dağılım**: Şehir bazlı satış haritası

### Müşteri Analitiği
- **Müşteri Segmentasyonu**: RFM analizi
- **Yaşam Boyu Değer**: Customer Lifetime Value
- **Churn Analizi**: Müşteri kaybı oranları
- **Davranış Analizi**: Site içi gezinme patterns

### Performans Metrikleri
- **Conversion Rate**: Ziyaretçi → Müşteri dönüşümü
- **Average Order Value**: Ortalama sepet tutarı
- **Cart Abandonment**: Sepet terk etme oranı
- **Return Rate**: İade oranları

## 6. Sistem Ayarları ve Güvenlik

### Site Konfigürasyonu
- **Genel Ayarlar**: Site adı, logo, favicon
- **SEO Ayarları**: Meta tags, sitemap
- **E-posta Şablonları**: Sipariş onayı, kargo bildirimi
- **Sosyal Medya Entegrasyonları**: Facebook Pixel, Google Analytics

### Güvenlik ve Yetkilendirme
- **Kullanıcı Rolleri**: Super Admin, Admin, Moderator
- **İzin Sistemi**: Modül bazlı erişim kontrolü
- **Audit Log**: Tüm admin işlemlerinin kaydı
- **Two-Factor Authentication**: Güvenli giriş