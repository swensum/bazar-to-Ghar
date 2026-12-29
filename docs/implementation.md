# Implementation notes

## Offers
The first active offer with a future end date applies its discount to products in `applicableCategories`.

## Cart
Stored in `localStorage` under `shopping_cart`. Items are added by product and package.

## Checkout
The order draft is kept in `sessionStorage` while the user is at eSewa, then saved to Firestore on success.

## Scroll restoration
`useScrollRestoration` restores position on Back/Forward once page height settles.

## Known limitations

**Payments and security**
- A coupon discount shows on screen, but eSewa is charged without it.
- The eSewa signing key is in front-end code. Signing and verification need a server.
- Orders are written by the browser.

**Broken or incomplete**
- Coupons: subscribers are saved as `couponCode` / `couponUsed`, but validation queries `coupon_code` / `coupon_used`.
- A coupon would be marked used before payment succeeds.
- Khalti and Cash on Delivery do not place orders.
- "Forgot your password?" does nothing.
- "Write a Review" only appears when a product has no reviews.

**Consistency**
- Prices show both `$` and `Rs`.
- Shipping and tax differ between the cart and checkout.
- Changing quantity or removing an item affects every package of that product.
- Package size does not change the price.
- Quick-view favorites bypass the shared favorites state.
