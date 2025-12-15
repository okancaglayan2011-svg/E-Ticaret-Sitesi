# Teknik Mimari ve Altyapı

## 1. Sistem Mimarisi

### Genel Mimari Yaklaşımı
```
Frontend (Next.js) ←→ API Gateway ←→ Microservices
                                    ├── User Service
                                    ├── Product Service
                                    ├── Order Service
                                    ├── Payment Service
                                    └── Notification Service
```

### Teknoloji Stack'i

#### Frontend
- **Framework**: Next.js 14 (App Router)
- **UI Library**: React 18 + TypeScript
- **Styling**: Tailwind CSS + Headless UI
- **State Management**: Zustand + React Query
- **Form Handling**: React Hook Form + Zod validation
- **Testing**: Jest + React Testing Library

#### Backend
- **Runtime**: Node.js 20 LTS
- **Framework**: Express.js + TypeScript
- **API**: RESTful + GraphQL (Apollo Server)
- **Authentication**: JWT + Refresh Tokens
- **Validation**: Joi/Zod schemas
- **Testing**: Jest + Supertest

#### Veritabanı
- **Primary DB**: PostgreSQL 15
- **Cache**: Redis 7
- **Search**: Elasticsearch 8
- **File Storage**: AWS S3 / Cloudinary
- **CDN**: CloudFlare

#### DevOps & Deployment
- **Containerization**: Docker + Docker Compose
- **Orchestration**: Kubernetes (production)
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)

## 2. Veritabanı Tasarımı

### Ana Tablolar
```sql
-- Kullanıcılar
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    birth_date DATE,
    gender VARCHAR(10),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    is_active BOOLEAN DEFAULT true
);

-- Kategoriler
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    parent_id UUID REFERENCES categories(id),
    description TEXT,
    image_url VARCHAR(500),
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true
);

-- Ürünler
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    short_description VARCHAR(500),
    sku VARCHAR(100) UNIQUE NOT NULL,
    category_id UUID REFERENCES categories(id),
    brand_id UUID REFERENCES brands(id),
    base_price DECIMAL(10,2) NOT NULL,
    compare_price DECIMAL(10,2),
    cost_price DECIMAL(10,2),
    weight DECIMAL(8,2),
    dimensions JSONB, -- {width, height, depth}
    images JSONB, -- Array of image URLs
    attributes JSONB, -- Flexible product attributes
    seo_title VARCHAR(255),
    seo_description VARCHAR(500),
    seo_keywords TEXT[],
    status VARCHAR(20) DEFAULT 'draft', -- draft, active, archived
    is_featured BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Ürün Varyantları
CREATE TABLE product_variants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    price DECIMAL(10,2),
    compare_price DECIMAL(10,2),
    attributes JSONB, -- {color: "red", size: "L"}
    inventory_quantity INTEGER DEFAULT 0,
    low_stock_threshold INTEGER DEFAULT 5,
    image_url VARCHAR(500),
    is_active BOOLEAN DEFAULT true
);

-- Siparişler
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_number VARCHAR(50) UNIQUE NOT NULL,
    user_id UUID REFERENCES users(id),
    status VARCHAR(20) DEFAULT 'pending',
    subtotal DECIMAL(10,2) NOT NULL,
    tax_amount DECIMAL(10,2) DEFAULT 0,
    shipping_amount DECIMAL(10,2) DEFAULT 0,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(10,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'TRY',
    shipping_address JSONB NOT NULL,
    billing_address JSONB,
    notes TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### İndeksler ve Performans
```sql
-- Arama performansı için indeksler
CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_brand ON products(brand_id);
CREATE INDEX idx_products_status ON products(status);
CREATE INDEX idx_products_featured ON products(is_featured);
CREATE INDEX idx_products_price ON products(base_price);

-- Full-text search için
CREATE INDEX idx_products_search ON products USING gin(to_tsvector('turkish', name || ' ' || description));

-- Sipariş performansı
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_date ON orders(created_at);
```

## 3. API Tasarımı

### RESTful API Endpoints
```typescript
// Ürün API'leri
GET    /api/products              // Ürün listesi (filtreleme, sayfalama)
GET    /api/products/:id          // Ürün detayı
POST   /api/products              // Yeni ürün (admin)
PUT    /api/products/:id          // Ürün güncelleme (admin)
DELETE /api/products/:id          // Ürün silme (admin)

// Kategori API'leri
GET    /api/categories            // Kategori listesi
GET    /api/categories/:id        // Kategori detayı
GET    /api/categories/:id/products // Kategorideki ürünler

// Sepet API'leri
GET    /api/cart                  // Sepet içeriği
POST   /api/cart/items            // Sepete ürün ekleme
PUT    /api/cart/items/:id        // Sepet item güncelleme
DELETE /api/cart/items/:id        // Sepetten ürün çıkarma

// Sipariş API'leri
GET    /api/orders                // Kullanıcı siparişleri
POST   /api/orders                // Yeni sipariş oluşturma
GET    /api/orders/:id            // Sipariş detayı
```

### GraphQL Schema
```graphql
type Product {
  id: ID!
  name: String!
  slug: String!
  description: String
  price: Float!
  comparePrice: Float
  images: [String!]!
  category: Category!
  brand: Brand!
  variants: [ProductVariant!]!
  reviews: [Review!]!
  averageRating: Float
  isInStock: Boolean!
}

type Query {
  products(
    filter: ProductFilter
    sort: ProductSort
    pagination: PaginationInput
  ): ProductConnection!
  
  product(id: ID, slug: String): Product
  
  searchProducts(
    query: String!
    filters: ProductFilter
  ): ProductConnection!
}

type Mutation {
  addToCart(productId: ID!, variantId: ID, quantity: Int!): Cart!
  updateCartItem(itemId: ID!, quantity: Int!): Cart!
  removeFromCart(itemId: ID!): Cart!
  
  createOrder(input: CreateOrderInput!): Order!
}
```

## 4. Güvenlik ve Performans

### Güvenlik Önlemleri
```typescript
// Rate Limiting
import rateLimit from 'express-rate-limit';

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 dakika
  max: 100, // IP başına maksimum 100 istek
  message: 'Çok fazla istek gönderdiniz, lütfen bekleyin.'
});

// CORS Konfigürasyonu
const corsOptions = {
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true,
  optionsSuccessStatus: 200
};

// Input Validation
import Joi from 'joi';

const productSchema = Joi.object({
  name: Joi.string().min(3).max(255).required(),
  price: Joi.number().positive().required(),
  categoryId: Joi.string().uuid().required()
});
```

### Caching Stratejisi
```typescript
// Redis Cache Implementation
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

// Ürün cache'i (1 saat)
const cacheProduct = async (productId: string, product: Product) => {
  await redis.setex(`product:${productId}`, 3600, JSON.stringify(product));
};

// Kategori cache'i (24 saat)
const cacheCategories = async (categories: Category[]) => {
  await redis.setex('categories', 86400, JSON.stringify(categories));
};

// Cache invalidation
const invalidateProductCache = async (productId: string) => {
  await redis.del(`product:${productId}`);
  await redis.del('categories'); // Kategori cache'ini de temizle
};
```

## 5. Ölçeklenebilirlik

### Horizontal Scaling
- **Load Balancer**: NGINX/HAProxy
- **Container Orchestration**: Kubernetes
- **Database Sharding**: Kullanıcı ID bazlı
- **CDN**: Static asset'ler için CloudFlare

### Monitoring ve Alerting
```yaml
# Prometheus configuration
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'okan-burada-api'
    static_configs:
      - targets: ['api:3000']
    metrics_path: '/metrics'

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
```

### Performance Optimization
- **Database Connection Pooling**: PgBouncer
- **Query Optimization**: EXPLAIN ANALYZE kullanımı
- **Image Optimization**: WebP format, lazy loading
- **Bundle Optimization**: Code splitting, tree shaking