# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/place-order.spec.ts >> add to cart and place an order as a guest >> buys a product without logging in
- Location: tests/e2e/place-order.spec.ts:162:2

# Error details

```
Error: one line in the guest cart

expect(locator).toHaveCount(expected) failed

Locator:  locator('#tbodyid tr')
Expected: 1
Received: 0
Timeout:  15000ms

Call log:
  - one line in the guest cart locator('#tbodyid tr') with timeout 15000ms
  - waiting for locator('#tbodyid tr')
    27 × locator resolved to 0 elements
       - unexpected value "0"

```

# Page snapshot

```yaml
- generic [active] [ref=f2e1]:
  - text:              
  - navigation [ref=f2e2]:
    - generic [ref=f2e3]:
      - link "PRODUCT STORE" [ref=f2e4]:
        - /url: index.html
      - list [ref=f2e7]:
        - listitem [ref=f2e8]:
          - link "Home (current)" [ref=f2e9]:
            - /url: index.html
            - text: Home
            - generic [ref=f2e10]: (current)
        - listitem [ref=f2e11]:
          - link "Contact" [ref=f2e12]:
            - /url: "#"
        - listitem [ref=f2e13]:
          - link "About us" [ref=f2e14]:
            - /url: "#"
        - listitem [ref=f2e15]:
          - link "Cart" [ref=f2e16]:
            - /url: "#"
        - listitem [ref=f2e17]:
          - link "Log in" [ref=f2e18]:
            - /url: "#"
        - listitem
        - listitem
        - listitem [ref=f2e19]:
          - link "Sign up" [ref=f2e20]:
            - /url: "#"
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
        - rowgroup [ref=f2e33]:
          - row [ref=f2e34]:
            - cell [ref=f2e35]
            - cell "Sony vaio i5" [ref=f2e37]
            - cell "790" [ref=f2e38]
            - cell [ref=f2e39]:
              - link "Delete" [ref=f2e40]:
                - /url: "#"
    - generic [ref=f2e41]:
      - heading "Total" [level=2] [ref=f2e42]
      - heading "790" [level=3] [ref=f2e45]
      - button "Place Order" [ref=f2e46]
  - generic [ref=f2e48]:
    - generic [ref=f2e51]:
      - heading "About Us" [level=4] [ref=f2e52]
      - paragraph [ref=f2e53]: We believe performance needs to be validated at every stage of the software development cycle and our open source compatible, massively scalable platform makes that a reality.
    - generic [ref=f2e56]:
      - heading "Get in Touch" [level=4] [ref=f2e57]
      - paragraph [ref=f2e58]: "Address: 2390 El Camino Real"
      - paragraph [ref=f2e59]: "Phone: +440 123456"
      - paragraph [ref=f2e60]: "Email: demo@blazemeter.com"
    - heading "PRODUCT STORE" [level=4] [ref=f2e64]
  - contentinfo [ref=f2e66]:
    - paragraph [ref=f2e67]: Copyright © Product Store
```

# Test source

```ts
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
  135 |         await api.cart.seed([ProductId.SAMSUNG_GALAXY_S6], { as: user });
  136 |       });
  137 | 
  138 |       await test.step(`fill the order form without ${missing}`, async () => {
  139 |         await cartPage.goto();
  140 |         await expect(cartPage.rows, 'the seeded line is listed').toHaveCount(1);
  141 |         await cartPage.openPlaceOrder();
  142 |         await cartPage.orderModal.fill(orderDetails(overrides));
  143 |       });
  144 | 
  145 |       await test.step('purchase is refused with an alert', async () => {
  146 |         expect(await cartPage.orderModal.purchaseExpectingAlert(), 'validation alert').toBe(MISSING_FIELDS_ALERT);
  147 |         await expect(cartPage.orderModal.root, 'order form stays open').toBeVisible();
  148 |         await expect(cartPage.confirmation.title, 'no purchase confirmation').toBeHidden();
  149 |       });
  150 | 
  151 |       await test.step('the cart is untouched', async () => {
  152 |         const items = await api.cart.items({ as: user });
  153 |         expect(items, 'server-side cart still holds the line').toHaveLength(1);
  154 |       });
  155 |     });
  156 |   }
  157 | });
  158 | 
  159 | test.describe('add to cart and place an order as a guest', { tag: '@regression' }, () => {
  160 |   test.use({ account: Account.GUEST });
  161 | 
  162 |   test('buys a product without logging in', async ({ homePage, productPage, cartPage, api }) => {
  163 |     const product = await api.products.byId(ProductId.SONY_VAIO_I5);
  164 | 
  165 |     // Start on the home page like a real visitor: only index.html sets the
  166 |     // `user` cookie a guest cart is keyed by.
  167 |     await test.step('open the home page logged out', async () => {
  168 |       await homePage.goto();
  169 |       await expect(homePage.navbar.login, 'Log in link is shown to a guest').toBeVisible();
  170 |     });
  171 | 
  172 |     await test.step(`add "${product.title}" to the cart`, async () => {
  173 |       await homePage.openProduct(product.title);
  174 |       await expect(productPage.name).toHaveText(product.title);
  175 |       expect(await productPage.addToCart(), 'guest add-to-cart alert (no trailing period)').toBe('Product added');
  176 |     });
  177 | 
  178 |     await test.step('the cart lists the product', async () => {
  179 |       await productPage.navbar.openCart();
> 180 |       await expect(cartPage.rows, 'one line in the guest cart').toHaveCount(1);
      |                                                                ^ Error: one line in the guest cart
  181 |       await expect(cartPage.total).toHaveText(String(product.price));
  182 |     });
  183 | 
  184 |     await test.step('place the order', async () => {
  185 |       await cartPage.openPlaceOrder();
  186 |       await cartPage.orderModal.fill(orderDetails());
  187 |       await cartPage.orderModal.purchase();
  188 |     });
  189 | 
  190 |     await test.step('the receipt charges the product price', async () => {
  191 |       expect((await cartPage.confirmation.receipt()).amount, 'receipt amount is the product price').toBe(product.price);
  192 |     });
  193 |   });
  194 | });
  195 | 
  196 | // Defects found while automating. Marked test.fail(): they pass while the bug
  197 | // is present and turn red once it is fixed, so the expectation gets updated.
  198 | test.describe('known defects', { tag: '@regression' }, () => {
  199 |   test.use({ account: Account.NEW_USER });
  200 | 
  201 |   test(
  202 |     "the receipt shows today's date",
  203 |     {
  204 |       annotation: {
  205 |         type: 'issue',
  206 |         description: 'Receipt date uses Date#getMonth(), which is 0-based: October shows as 9',
  207 |       },
  208 |     },
  209 |     async ({ cartPage, api, user }) => {
  210 |       await test.step('order one product', async () => {
  211 |         await api.cart.seed([ProductId.SAMSUNG_GALAXY_S6], { as: user });
  212 |         await cartPage.goto();
  213 |         await expect(cartPage.rows, 'the seeded line is listed').toHaveCount(1);
  214 |         await cartPage.openPlaceOrder();
  215 |         await cartPage.orderModal.fill(orderDetails());
  216 |         await cartPage.orderModal.purchase();
  217 |       });
  218 | 
  219 |       // Only the date assertion below is expected to fail: a broken setup above
  220 |       // still fails the test instead of being masked as "expected".
  221 |       test.fail();
  222 | 
  223 |       await test.step('the receipt is dated today', async () => {
  224 |         const receipt = await cartPage.confirmation.receipt();
  225 |         expect(receipt.date, 'receipt date, with a 1-based month').toBe(formatDate(now(), DateFormat.RECEIPT));
  226 |       });
  227 |     },
  228 |   );
  229 | 
  230 |   test(
  231 |     'an empty cart cannot be ordered',
  232 |     { annotation: { type: 'issue', description: 'Purchase succeeds with an empty cart and shows "Amount: 0 USD"' } },
  233 |     async ({ cartPage }) => {
  234 |       await test.step('try to order from an empty cart', async () => {
  235 |         await cartPage.goto();
  236 |         await expect(cartPage.rows, 'the cart is empty').toHaveCount(0);
  237 |         await cartPage.openPlaceOrder();
  238 |         await cartPage.orderModal.fill(orderDetails());
  239 |         await cartPage.orderModal.purchase();
  240 |       });
  241 | 
  242 |       // Only the assertion below is expected to fail — see the date defect above.
  243 |       test.fail();
  244 | 
  245 |       await test.step('no purchase is confirmed', async () => {
  246 |         await expect(cartPage.confirmation.title, 'no confirmation for an empty cart').toBeHidden();
  247 |       });
  248 |     },
  249 |   );
  250 | });
  251 | 
```