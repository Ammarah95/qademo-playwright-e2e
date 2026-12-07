# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/cart.spec.js >> Shopping cart (guest) >> with items >> increasing quantity recalculates line subtotal and order total
- Location: tests/e2e/cart.spec.js:43:5

# Error details

```
Error: expect(locator).toHaveText(expected) failed

Locator:  getByTestId('cart-item-subtotal-18')
Expected: "$1200.00"
Received: "$1,200.00"
Timeout:  10000ms

Call log:
  - Expect "toHaveText" getByTestId('cart-item-subtotal-18') with timeout 10000ms
  - waiting for getByTestId('cart-item-subtotal-18')
    24 × locator resolved to <p data-testid="cart-item-subtotal-18" class="text-xl font-bold text-slate-900">$1,200.00</p>
       - unexpected value "$1,200.00"

```

```yaml
- paragraph: $1,200.00
```

# Test source

```ts
  1  | const { test, expect } = require('../../src/fixtures/test-fixtures');
  2  | const { formatPrice, sumPrices } = require('../../src/utils/price');
  3  | const messages = require('../../src/data/messages');
  4  | 
  5  | test.describe('Shopping cart (guest)', () => {
  6  |   test('empty cart shows empty state with "Continue Shopping"', { tag: '@smoke' }, async ({ cartPage, page }) => {
  7  |     await cartPage.open();
  8  |     await expect(cartPage.emptyHeading).toHaveText(messages.cart.empty);
  9  |     await cartPage.emptyContinueShopping.click();
  10 |     await expect(page).toHaveURL(/\/catalog$/);
  11 |   });
  12 | 
  13 |   test.describe('with items', () => {
  14 |     /** @type {{id:number,name:string,price:number,slug:string}[]} */
  15 |     let products;
  16 | 
  17 |     test.beforeEach(async ({ catalogPage, inStockProducts }) => {
  18 |       products = inStockProducts.slice(0, 2);
  19 |       await catalogPage.open();
  20 |       for (const p of products) await catalogPage.addToCart(p.id);
  21 |       await expect(catalogPage.navbar.cartBadge).toHaveText(String(products.length));
  22 |     });
  23 | 
  24 |     test('lists added items with correct name, price and totals', { tag: '@smoke' }, async ({ cartPage }) => {
  25 |       await cartPage.open();
  26 |       await expect(cartPage.itemCount).toHaveText(`${products.length} items in your cart`);
  27 |       await expect(cartPage.items).toHaveCount(products.length);
  28 | 
  29 |       for (const p of products) {
  30 |         const item = cartPage.item(p.id);
  31 |         await expect(item.name).toHaveText(p.name);
  32 |         await expect(item.price).toHaveText(formatPrice(p.price));
  33 |         await expect(item.quantity).toHaveText('1');
  34 |         await expect(item.subtotal).toHaveText(formatPrice(p.price));
  35 |       }
  36 | 
  37 |       const expectedTotal = formatPrice(sumPrices(...products.map((p) => p.price)));
  38 |       await expect(cartPage.subtotal).toHaveText(expectedTotal);
  39 |       await expect(cartPage.shipping).toHaveText('Free');
  40 |       await expect(cartPage.total).toHaveText(expectedTotal);
  41 |     });
  42 | 
  43 |     test('increasing quantity recalculates line subtotal and order total', { tag: '@regression' }, async ({ cartPage }) => {
  44 |       const [p1, p2] = products;
  45 |       await cartPage.open();
  46 |       await cartPage.increaseQuantity(p1.id, 2);
  47 | 
  48 |       await expect(cartPage.item(p1.id).quantity).toHaveText('3');
> 49 |       await expect(cartPage.item(p1.id).subtotal).toHaveText(formatPrice(sumPrices(p1.price, p1.price, p1.price)));
     |                                                   ^ Error: expect(locator).toHaveText(expected) failed
  50 |       await expect(cartPage.total).toHaveText(formatPrice(sumPrices(p1.price * 3, p2.price)));
  51 |       await expect(cartPage.navbar.cartBadge).toHaveText('4');
  52 |     });
  53 | 
  54 |     test('decrease is disabled at quantity 1 and works above it', { tag: '@regression' }, async ({ cartPage }) => {
  55 |       const [p1] = products;
  56 |       await cartPage.open();
  57 |       await expect(cartPage.item(p1.id).decrease).toBeDisabled();
  58 | 
  59 |       await cartPage.increaseQuantity(p1.id);
  60 |       await expect(cartPage.item(p1.id).decrease).toBeEnabled();
  61 |       await cartPage.decreaseQuantity(p1.id);
  62 |       await expect(cartPage.item(p1.id).quantity).toHaveText('1');
  63 |       await expect(cartPage.item(p1.id).decrease).toBeDisabled();
  64 |     });
  65 | 
  66 |     test('removing an item updates the list and total', { tag: '@regression' }, async ({ cartPage }) => {
  67 |       const [p1, p2] = products;
  68 |       await cartPage.open();
  69 |       await cartPage.removeItem(p1.id);
  70 | 
  71 |       await expect(cartPage.item(p1.id).root).toBeHidden();
  72 |       await expect(cartPage.items).toHaveCount(1);
  73 |       await expect(cartPage.total).toHaveText(formatPrice(p2.price));
  74 |       await expect(cartPage.navbar.cartBadge).toHaveText('1');
  75 |     });
  76 | 
  77 |     test('"Clear Cart" empties the cart', { tag: '@regression' }, async ({ cartPage }) => {
  78 |       await cartPage.open();
  79 |       await cartPage.clearCart();
  80 |       await expect(cartPage.emptyHeading).toBeVisible();
  81 |       await expect(cartPage.navbar.cartBadge).toBeHidden();
  82 |     });
  83 | 
  84 |     test('cart persists after a page reload', { tag: '@regression' }, async ({ cartPage }) => {
  85 |       await cartPage.open();
  86 |       await cartPage.reload();
  87 |       await expect(cartPage.items).toHaveCount(products.length);
  88 |     });
  89 | 
  90 |     test('guest is redirected to login when proceeding to checkout', { tag: '@smoke' }, async ({ cartPage, loginPage, page }) => {
  91 |       await cartPage.open();
  92 |       await cartPage.proceedToCheckout();
  93 |       await expect(page).toHaveURL(/\/login/);
  94 |       await expect(loginPage.heading).toHaveText('Welcome Back');
  95 |     });
  96 |   });
  97 | });
  98 | 
```