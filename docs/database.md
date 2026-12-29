# Database (Cloud Firestore)

| Collection | Fields |
| --- | --- |
| `categories` | name, imageUrl, description, createdAt, updatedAt |
| `products` | name, description, price (number), imageUrl, categoryId, categories (array of names), inStock, createdAt, material, productTypes (array) |
| `offers` | title, subtitle, endDate, isActive, discountPercentage, applicableCategories |
| `blog_posts` | title, summary, content (Markdown), imageUrl, readTime, authorName, createdAt, publishDate, slug, isPublished |
| `customer_reviews` | product_id, customer_name, customer_email, customer_image, review_title, rating, review_text, topic, is_active, created_at |
| `orders` | userId, email, firstName, lastName, address, city, area, items, subtotal, shippingCharge, discount, grandTotal, paymentMethod, transactionCode, transactionUuid, totalAmountPaid, status, createdAt |
| `subscribers` | email, couponCode, couponUsed, createdAt |
| `contact_messages` | name, email, phone, subject, message, createdAt, isRead |

## Naming rules
- Category names are matched as exact text. The code expects `Fruits`, `Vegitables` (this spelling), `Dairy`, `Bakery`, `Beverages`.
- `productTypes` values: `Best Seller`, `New Product`, `Special Product`.

## Composite indexes

| Collection | Fields |
| --- | --- |
| offers | isActive ↑, endDate ↓ |
| blog_posts | isPublished ↑, publishDate ↓ |
| customer_reviews | is_active ↑, created_at ↓ |
| customer_reviews | product_id ↑, is_active ↑, created_at ↓ |
| orders | userId ↑, createdAt ↓ |

## Starter security rules
A development starting point. Test it in the Rules Playground before use.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{col}/{id} {
      allow read: if col in ['products', 'categories', 'offers'];
    }
    match /blog_posts/{id} {
      allow read: if resource.data.isPublished == true;
    }
    match /customer_reviews/{id} {
      allow read: if resource.data.is_active == true;
      allow create: if true;
    }
    match /contact_messages/{id} {
      allow create: if true;
    }
    match /subscribers/{id} {
      // Weak: exposes subscriber emails. Move this to a server.
      allow read, create: if true;
    }
    match /orders/{id} {
      allow create: if request.resource.data.userId == null
        || (request.auth != null && request.resource.data.userId == request.auth.uid);
      allow read: if request.auth != null && resource.data.userId == request.auth.uid;
    }
  }
}
```

These rules cannot stop someone from creating a fake "paid" order. Only server-side payment verification can.
