# Ödeme Sistemi ve Güvenlik Altyapısı

## 1. Ödeme Yöntemleri

### Kredi/Banka Kartları
- **Desteklenen Kartlar**: Visa, Mastercard, American Express, Troy
- **3D Secure**: Zorunlu güvenli ödeme
- **Taksit Seçenekleri**: 2-12 taksit (banka kampanyalarına göre)
- **Saklı Kart**: Güvenli kart saklama (tokenization)

### Alternatif Ödeme Yöntemleri
- **Havale/EFT**: %3 ekstra indirim
- **Kapıda Ödeme**: Nakit veya kredi kartı
- **Dijital Cüzdanlar**: PayPal, Apple Pay, Google Pay
- **BNPL**: Trendyol Pay, Hepsiburada Pay entegrasyonu

### Kurumsal Ödeme
- **Açık Hesap**: Onaylı kurumsal müşteriler
- **Fatura Ödemesi**: 30-60-90 gün vadeli
- **Toplu Ödeme**: Çoklu sipariş tek ödeme

## 2. Ödeme Altyapısı

### Payment Gateway Entegrasyonları
```typescript
// İyzico Integration
import Iyzipay from 'iyzipay';

const iyzipay = new Iyzipay({
    apiKey: process.env.IYZICO_API_KEY,
    secretKey: process.env.IYZICO_SECRET_KEY,
    uri: process.env.IYZICO_BASE_URL
});

// Ödeme isteği oluşturma
const createPaymentRequest = async (orderData: OrderData) => {
    const request = {
        locale: Iyzipay.LOCALE.TR,
        conversationId: orderData.orderId,
        price: orderData.totalAmount.toString(),
        paidPrice: orderData.totalAmount.toString(),
        currency: Iyzipay.CURRENCY.TRY,
        installment: orderData.installment || 1,
        basketId: orderData.basketId,
        paymentChannel: Iyzipay.PAYMENT_CHANNEL.WEB,
        paymentGroup: Iyzipay.PAYMENT_GROUP.PRODUCT,
        
        // Müşteri bilgileri
        buyer: {
            id: orderData.customer.id,
            name: orderData.customer.firstName,
            surname: orderData.customer.lastName,
            gsmNumber: orderData.customer.phone,
            email: orderData.customer.email,
            identityNumber: orderData.customer.tcNo,
            registrationAddress: orderData.customer.address,
            ip: orderData.customerIp,
            city: orderData.customer.city,
            country: 'Turkey'
        },
        
        // Sepet detayları
        basketItems: orderData.items.map(item => ({
            id: item.productId,
            name: item.productName,
            category1: item.category,
            itemType: Iyzipay.BASKET_ITEM_TYPE.PHYSICAL,
            price: item.price.toString()
        }))
    };
    
    return new Promise((resolve, reject) => {
        iyzipay.payment.create(request, (err, result) => {
            if (err) reject(err);
            else resolve(result);
        });
    });
};
```

### Stripe Integration (Uluslararası)
```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

// Payment Intent oluşturma
const createPaymentIntent = async (amount: number, currency: string = 'try') => {
    const paymentIntent = await stripe.paymentIntents.create({
        amount: amount * 100, // Stripe kuruş cinsinden çalışır
        currency: currency,
        automatic_payment_methods: {
            enabled: true,
        },
        metadata: {
            orderId: orderData.orderId,
            customerId: orderData.customerId
        }
    });
    
    return paymentIntent;
};

// Webhook handling
app.post('/webhook/stripe', express.raw({type: 'application/json'}), (req, res) => {
    const sig = req.headers['stripe-signature'];
    let event;
    
    try {
        event = stripe.webhooks.constructEvent(req.body, sig, process.env.STRIPE_WEBHOOK_SECRET);
    } catch (err) {
        console.log(`Webhook signature verification failed.`, err.message);
        return res.status(400).send(`Webhook Error: ${err.message}`);
    }
    
    // Ödeme durumu güncelleme
    if (event.type === 'payment_intent.succeeded') {
        const paymentIntent = event.data.object;
        updateOrderPaymentStatus(paymentIntent.metadata.orderId, 'paid');
    }
    
    res.json({received: true});
});
```

## 3. Güvenlik Önlemleri

### SSL/TLS Güvenliği
- **SSL Sertifikası**: Let's Encrypt veya Wildcard SSL
- **HSTS**: HTTP Strict Transport Security
- **TLS 1.3**: En güncel şifreleme protokolü
- **Certificate Pinning**: Mobil uygulamalar için

### PCI DSS Compliance
```typescript
// Kart bilgilerini asla sunucuda saklamayız
interface PaymentForm {
    // Güvenli alanlar
    cardNumber: string;      // Tokenize edilir
    expiryMonth: string;     // Tokenize edilir  
    expiryYear: string;      // Tokenize edilir
    cvv: string;            // Hiç saklanmaz
    
    // Güvenli olmayan alanlar
    cardHolderName: string; // Şifrelenmiş saklanabilir
}

// Tokenization örneği
const tokenizeCard = async (cardData: PaymentForm) => {
    // Kart bilgileri payment gateway'e gönderilir
    const tokenResponse = await paymentGateway.tokenize({
        cardNumber: cardData.cardNumber,
        expiryMonth: cardData.expiryMonth,
        expiryYear: cardData.expiryYear
    });
    
    // Sadece token saklanır
    return {
        cardToken: tokenResponse.token,
        lastFourDigits: cardData.cardNumber.slice(-4),
        cardBrand: detectCardBrand(cardData.cardNumber),
        expiryMonth: cardData.expiryMonth,
        expiryYear: cardData.expiryYear
    };
};
```

### Fraud Detection
```typescript
// Şüpheli işlem tespiti
interface FraudDetectionRules {
    // Hız limitleri
    maxTransactionsPerHour: number;
    maxAmountPerDay: number;
    
    // Coğrafi kontroller
    allowedCountries: string[];
    suspiciousCountries: string[];
    
    // Davranış analizi
    unusualPurchasePattern: boolean;
    newCustomerHighAmount: boolean;
    multipleFailedAttempts: boolean;
}

const checkFraudRisk = async (orderData: OrderData, customerHistory: CustomerHistory) => {
    const riskScore = 0;
    
    // Yüksek tutar kontrolü
    if (orderData.totalAmount > 10000 && customerHistory.totalOrders < 3) {
        riskScore += 30;
    }
    
    // IP kontrolü
    const ipInfo = await getIpGeolocation(orderData.customerIp);
    if (ipInfo.country !== 'TR') {
        riskScore += 20;
    }
    
    // Hızlı işlem kontrolü
    const recentTransactions = await getRecentTransactions(orderData.customerId, 1); // Son 1 saat
    if (recentTransactions.length > 5) {
        riskScore += 40;
    }
    
    return {
        riskScore,
        riskLevel: riskScore > 70 ? 'HIGH' : riskScore > 40 ? 'MEDIUM' : 'LOW',
        requiresManualReview: riskScore > 70
    };
};
```

### Data Encryption
```typescript
import crypto from 'crypto';

// Hassas verilerin şifrelenmesi
class EncryptionService {
    private readonly algorithm = 'aes-256-gcm';
    private readonly secretKey = process.env.ENCRYPTION_KEY;
    
    encrypt(text: string): string {
        const iv = crypto.randomBytes(16);
        const cipher = crypto.createCipher(this.algorithm, this.secretKey);
        cipher.setAAD(Buffer.from('additional-data'));
        
        let encrypted = cipher.update(text, 'utf8', 'hex');
        encrypted += cipher.final('hex');
        
        const authTag = cipher.getAuthTag();
        
        return iv.toString('hex') + ':' + authTag.toString('hex') + ':' + encrypted;
    }
    
    decrypt(encryptedData: string): string {
        const parts = encryptedData.split(':');
        const iv = Buffer.from(parts[0], 'hex');
        const authTag = Buffer.from(parts[1], 'hex');
        const encrypted = parts[2];
        
        const decipher = crypto.createDecipher(this.algorithm, this.secretKey);
        decipher.setAAD(Buffer.from('additional-data'));
        decipher.setAuthTag(authTag);
        
        let decrypted = decipher.update(encrypted, 'hex', 'utf8');
        decrypted += decipher.final('utf8');
        
        return decrypted;
    }
}
```

## 4. Ödeme Akışı

### Checkout Process
```typescript
// 1. Sepet doğrulama
const validateCart = async (cartId: string) => {
    const cart = await getCart(cartId);
    
    // Stok kontrolü
    for (const item of cart.items) {
        const product = await getProduct(item.productId);
        if (product.stock < item.quantity) {
            throw new Error(`${product.name} için yeterli stok yok`);
        }
    }
    
    // Fiyat kontrolü
    const calculatedTotal = calculateCartTotal(cart);
    if (Math.abs(calculatedTotal - cart.total) > 0.01) {
        throw new Error('Sepet tutarı güncel değil');
    }
    
    return cart;
};

// 2. Sipariş oluşturma
const createOrder = async (orderData: CreateOrderData) => {
    const transaction = await db.beginTransaction();
    
    try {
        // Sipariş kaydı
        const order = await db.orders.create({
            ...orderData,
            status: 'pending_payment',
            orderNumber: generateOrderNumber()
        });
        
        // Stok rezervasyonu
        for (const item of orderData.items) {
            await db.products.update(
                { id: item.productId },
                { $inc: { reservedStock: item.quantity } }
            );
        }
        
        await transaction.commit();
        return order;
        
    } catch (error) {
        await transaction.rollback();
        throw error;
    }
};

// 3. Ödeme işlemi
const processPayment = async (orderId: string, paymentData: PaymentData) => {
    const order = await getOrder(orderId);
    
    // Fraud kontrolü
    const fraudCheck = await checkFraudRisk(order, paymentData);
    if (fraudCheck.riskLevel === 'HIGH') {
        await updateOrderStatus(orderId, 'fraud_review');
        throw new Error('Ödeme güvenlik kontrolünde bekletildi');
    }
    
    // Payment gateway'e istek
    const paymentResult = await paymentGateway.charge({
        amount: order.totalAmount,
        currency: 'TRY',
        source: paymentData.cardToken,
        orderId: orderId
    });
    
    if (paymentResult.status === 'succeeded') {
        await updateOrderStatus(orderId, 'paid');
        await releaseStockReservation(orderId);
        await sendOrderConfirmationEmail(orderId);
    } else {
        await updateOrderStatus(orderId, 'payment_failed');
        await releaseStockReservation(orderId);
    }
    
    return paymentResult;
};
```

## 5. Compliance ve Yasal Gereklilikler

### KVKK Uyumu
- **Açık Rıza**: Ödeme verilerinin işlenmesi için
- **Veri Minimizasyonu**: Sadece gerekli bilgilerin toplanması
- **Saklama Süresi**: Yasal zorunluluk süresi kadar
- **Silme Hakkı**: Müşteri talebi üzerine veri silme

### Finansal Raporlama
```typescript
// Günlük ödeme raporu
const generateDailyPaymentReport = async (date: Date) => {
    const payments = await db.payments.find({
        createdAt: {
            $gte: startOfDay(date),
            $lte: endOfDay(date)
        }
    });
    
    return {
        totalTransactions: payments.length,
        totalAmount: payments.reduce((sum, p) => sum + p.amount, 0),
        successfulPayments: payments.filter(p => p.status === 'succeeded').length,
        failedPayments: payments.filter(p => p.status === 'failed').length,
        refunds: payments.filter(p => p.type === 'refund').length,
        
        // Ödeme yöntemi dağılımı
        paymentMethods: {
            creditCard: payments.filter(p => p.method === 'credit_card').length,
            bankTransfer: payments.filter(p => p.method === 'bank_transfer').length,
            cashOnDelivery: payments.filter(p => p.method === 'cod').length
        }
    };
};
```

### Vergi Entegrasyonu
- **KDV Hesaplama**: Otomatik vergi hesaplama
- **E-Fatura**: Gelir İdaresi entegrasyonu
- **E-Arşiv**: Bireysel müşteriler için
- **Vergi Raporu**: Aylık vergi beyannamesi hazırlığı