# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/place-order.spec.ts >> add to cart and place an order >> buys a product picked from the catalog
- Location: tests/e2e/place-order.spec.ts:10:2

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: one line in the cart

expect(locator).toHaveCount(expected) failed

Locator:  locator('#tbodyid tr')
Expected: 1
Received: 0

Call log:
  - one line in the cart locator('#tbodyid tr') with timeout 15000ms
  - waiting for locator('#tbodyid tr')
    33 × locator resolved to 0 elements
       - unexpected value "0"
  - Test timeout of 60000ms exceeded.

```

# Page snapshot

```yaml
- generic [active] [ref=f2e1]:
  - text:             
  - navigation [ref=f2e2]:
    - generic [ref=f2e3]:
      - link "PRODUCT STORE" [ref=f2e4] [cursor=pointer]:
        - /url: index.html
      - list [ref=f2e7]:
        - listitem [ref=f2e8]:
          - link "Home (current)" [ref=f2e9] [cursor=pointer]:
            - /url: index.html
            - text: Home
            - generic [ref=f2e10]: (current)
        - listitem [ref=f2e11]:
          - link "Contact" [ref=f2e12] [cursor=pointer]:
            - /url: "#"
        - listitem [ref=f2e13]:
          - link "About us" [ref=f2e14] [cursor=pointer]:
            - /url: "#"
        - listitem [ref=f2e15]:
          - link "Cart" [ref=f2e16] [cursor=pointer]:
            - /url: "#"
        - listitem
        - listitem [ref=f2e17]:
          - link "Log out" [ref=f2e18] [cursor=pointer]:
            - /url: "#"
        - listitem [ref=f2e19]:
          - link "Welcome qa-20261211-182049-7cc3c0e0" [ref=f2e20] [cursor=pointer]:
            - /url: "#"
        - listitem
  - generic [ref=f2e22]:
    - generic [ref=f2e23]:
      - heading "Products" [level=2] [ref=f2e24]
      - table [ref=f2e26]:
        - rowgroup [ref=f2e27]:
          - row [ref=f2e28]:
            - columnheader "Pic" [ref=f2e29]
            - columnheader "Title" [ref=f2e30]
            - columnheader "Price" [ref=f2e31]
            - columnheader "x" [ref=f2e32]
        - rowgroup
    - generic [ref=f2e33]:
      - heading "Total" [level=2] [ref=f2e34]
      - generic:
        - generic:
          - heading [level=3]
      - button "Place Order" [ref=f2e35]
  - generic [ref=f2e37]:
    - generic [ref=f2e40]:
      - heading "About Us" [level=4] [ref=f2e41]
      - paragraph [ref=f2e42]: We believe performance needs to be validated at every stage of the software development cycle and our open source compatible, massively scalable platform makes that a reality.
    - generic [ref=f2e45]:
      - heading "Get in Touch" [level=4] [ref=f2e46]
      - paragraph [ref=f2e47]: "Address: 2390 El Camino Real"
      - paragraph [ref=f2e48]: "Phone: +440 123456"
      - paragraph [ref=f2e49]: "Email: demo@blazemeter.com"
    - heading "PRODUCT STORE" [level=4] [ref=f2e53]
  - contentinfo [ref=f2e55]:
    - paragraph [ref=f2e56]: Copyright © Product Store
```

# Test source

```ts
  1   | import { Account, DateFormat, expect, formatDate, now, orderDetails, ProductId, test } from '@fixtures';
  2   | 
  3   | const MISSING_FIELDS_ALERT = 'Please fill out Name and Creditcard.';
  4   | 
  5   | // Every test gets its own freshly signed-up user: the cart lives server-side
  6   | // per user and a purchase empties it, so a shared account would race.
  7   | test.describe('add to cart and place an order', { tag: '@regression' }, () => {
  8   |   test.use({ account: Account.NEW_USER });
  9   | 
  10  |   test(
  11  |     'buys a product picked from the catalog',
  12  |     { tag: '@smoke' },
  13  |     async ({ page, homePage, productPage, cartPage, api, user }) => {
  14  |       const product = await api.products.byId(ProductId.SAMSUNG_GALAXY_S6);
  15  |       const order = orderDetails();
  16  | 
  17  |       await test.step('open the home page logged in', async () => {
  18  |         await homePage.goto();
  19  |         await expect(homePage.navbar.welcome).toHaveText(`Welcome ${user.username}`);
  20  |       });
  21  | 
  22  |       await test.step(`open "${product.title}" from the catalog`, async () => {
  23  |         await homePage.openProduct(product.title);
  24  |         await expect(productPage.name).toHaveText(product.title);
  25  |         await expect(productPage.price).toContainText(`$${product.price}`);
  26  |       });
  27  | 
  28  |       await test.step('add it to the cart', async () => {
  29  |         expect(await productPage.addToCart(), 'add-to-cart confirmation alert').toBe('Product added.');
  30  |       });
  31  | 
  32  |       await test.step('the cart lists the product and its price as the total', async () => {
  33  |         await productPage.navbar.openCart();
> 34  |         await expect(cartPage.rows, 'one line in the cart').toHaveCount(1);
      |                                                            ^ Error: one line in the cart
  35  |         expect(await cartPage.items(), 'cart line matches the product').toEqual([
  36  |           { title: product.title, price: product.price },
  37  |         ]);
  38  |         await expect(cartPage.total).toHaveText(String(product.price));
  39  |       });
  40  | 
  41  |       await test.step('place the order', async () => {
  42  |         await cartPage.openPlaceOrder();
  43  |         await expect(cartPage.orderModal.total).toHaveText(`Total: ${product.price}`);
  44  |         await cartPage.orderModal.fill(order);
  45  |         await cartPage.orderModal.purchase();
  46  |       });
  47  | 
  48  |       await test.step('the receipt matches the order', async () => {
  49  |         await expect(cartPage.confirmation.title).toHaveText('Thank you for your purchase!');
  50  |         const receipt = await cartPage.confirmation.receipt();
  51  |         expect(receipt, 'receipt amount, card and name').toMatchObject({
  52  |           amount: product.price,
  53  |           card: order.card,
  54  |           name: order.name,
  55  |         });
  56  |         expect(receipt.id, 'receipt has an order id').toBeGreaterThan(0);
  57  |       });
  58  | 
  59  |       await test.step('confirming returns home with an empty cart', async () => {
  60  |         await cartPage.confirmation.confirm();
  61  |         await expect(page, 'redirected to the home page').toHaveURL(/\/index\.html$/);
  62  |         await expect
  63  |           .poll(() => api.cart.items({ as: user }), { message: 'cart is emptied after the purchase' })
  64  |           .toHaveLength(0);
  65  |       });
  66  |     },
  67  |   );
  68  | 
  69  |   test('orders several products, one of them twice, for their summed total', async ({ cartPage, api, user }) => {
  70  |     const ids = [ProductId.SAMSUNG_GALAXY_S6, ProductId.SAMSUNG_GALAXY_S6, ProductId.NOKIA_LUMIA_1520];
  71  |     const products = await api.products.byIds(ids);
  72  |     const total = products.reduce((sum, product) => sum + product.price, 0);
  73  | 
  74  |     await test.step('seed the cart over the API', async () => {
  75  |       await api.cart.seed(ids, { as: user });
  76  |     });
  77  | 
  78  |     await test.step('the cart lists every line and sums the total', async () => {
  79  |       await cartPage.goto();
  80  |       await expect(cartPage.rows, `${ids.length} lines in the cart`).toHaveCount(ids.length);
  81  |       await expect(cartPage.total).toHaveText(String(total));
  82  |       const titles = (await cartPage.items()).map((item) => item.title);
  83  |       expect(titles.sort(), 'cart lines match the seeded products').toEqual(
  84  |         products.map((product) => product.title).sort(),
  85  |       );
  86  |     });
  87  | 
  88  |     await test.step('place the order', async () => {
  89  |       await cartPage.openPlaceOrder();
  90  |       await expect(cartPage.orderModal.total).toHaveText(`Total: ${total}`);
  91  |       await cartPage.orderModal.fill(orderDetails());
  92  |       await cartPage.orderModal.purchase();
  93  |     });
  94  | 
  95  |     await test.step('the receipt charges the summed total', async () => {
  96  |       expect((await cartPage.confirmation.receipt()).amount, 'receipt amount is the sum of all lines').toBe(total);
  97  |     });
  98  |   });
  99  | 
  100 |   test('removing a line updates the cart and its total', async ({ cartPage, api, user }) => {
  101 |     const [kept, removed] = await Promise.all([
  102 |       api.products.byId(ProductId.SAMSUNG_GALAXY_S6),
  103 |       api.products.byId(ProductId.NOKIA_LUMIA_1520),
  104 |     ]);
  105 | 
  106 |     await test.step('seed two products over the API', async () => {
  107 |       await api.cart.seed([kept.id, removed.id], { as: user });
  108 |     });
  109 | 
  110 |     await test.step(`delete "${removed.title}" from the cart`, async () => {
  111 |       await cartPage.goto();
  112 |       await expect(cartPage.rows, 'both seeded lines are listed').toHaveCount(2);
  113 |       await cartPage.deleteItem(removed.title);
  114 |     });
  115 | 
  116 |     await test.step('only the kept product remains, in the UI and on the server', async () => {
  117 |       await expect(cartPage.rows, 'one line left').toHaveCount(1);
  118 |       await expect(cartPage.row(kept.title), `"${kept.title}" is still listed`).toBeVisible();
  119 |       await expect(cartPage.total).toHaveText(String(kept.price));
  120 |       const items = await api.cart.items({ as: user });
  121 |       expect(
  122 |         items.map((item) => item.prod_id),
  123 |         'server-side cart holds only the kept product',
  124 |       ).toEqual([kept.id]);
  125 |     });
  126 |   });
  127 | 
  128 |   for (const [missing, overrides] of [
  129 |     ['name', { name: '' }],
  130 |     ['credit card', { card: '' }],
  131 |     ['name and credit card', { name: '', card: '' }],
  132 |   ] as const) {
  133 |     test(`refuses to purchase without ${missing}`, async ({ cartPage, api, user }) => {
  134 |       await test.step('seed one product over the API', async () => {
```