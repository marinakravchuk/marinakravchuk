![Maryna Kravchuk — Senior QA Automation Engineer / SDET](./header.svg)

[**Portfolio**](https://marynakravchuk.com/) · [Playwright walkthrough](https://marynakravchuk.com/assets/tour.html) · [Test design & bug reports](https://marynakravchuk.com/assets/test-design.html) · [LinkedIn](https://www.linkedin.com/in/maryna-kravchuk/)

I build **Playwright and TypeScript** frameworks for web applications and APIs. I start with what could go wrong for a customer, then design tests that show the team exactly where a failure happened.

## [FORMA](https://github.com/marinakravchuk/forma) · Marketplace test automation

**Two tabs submit the same shopping bag. How many orders does the buyer see?**

I open two tabs in one browser session and submit both checkouts concurrently. Either tab can win. The test checks the confirmation, the rejected submission and the buyer’s order history. Only one order should exist.

[Manual case](https://github.com/marinakravchuk/forma/blob/main/docs/test-cases/E2E-TABS-004.md) → [Test data](https://github.com/marinakravchuk/forma/blob/main/tests/e2e/multitab/E2E-TABS-004/E2E-TABS-004.data.json) → [Playwright test](https://github.com/marinakravchuk/forma/blob/main/tests/e2e/multitab/E2E-TABS-004/E2E-TABS-004.spec.ts)

Each of the **99 automated tests** has a matching manual case. Here are three more risks covered by the suite.

| Test layer | What the customer should be able to rely on |
| --- | --- |
| [API · Refunds](https://github.com/marinakravchuk/forma/blob/main/tests/api/order/API-ORDER-005/API-ORDER-005.spec.ts) | When two sellers cancel separately, shipping is refunded only once. |
| [UI · Registration](https://github.com/marinakravchuk/forma/blob/main/tests/ui/auth/AUTH-006/AUTH-006.spec.ts) | A seller who enters a duplicate email sees an error and keeps the shop name. |
| [Mocked API · Recovery](https://github.com/marinakravchuk/forma/blob/main/tests/mocked/checkout/MOCK-CHECKOUT-003/MOCK-CHECKOUT-003.spec.ts) | After a server error, the buyer can retry without retyping the delivery details. |

[Explore the framework](https://github.com/marinakravchuk/forma/tree/main/framework/src) · [GitHub Actions](https://github.com/marinakravchuk/forma/actions) · [Open the marketplace](https://marynakravchuk.com/forma/)
