# Payment integration

CalmFlex uses Razorpay for online payments and Cash on Delivery for offline orders.

## API contract

- `POST /api/orders` receives `{ customer, items, paymentMethod: "cod" }` and persists a COD order.
- `POST /api/payments/create-order` receives `{ customer, items }` and returns `{ id, orderId, amount, currency }`.
- Razorpay checkout returns `razorpay_payment_id`, `razorpay_order_id`, and `razorpay_signature`.
- `POST /api/payments/verify` validates the signature and confirms the captured payment with Razorpay before marking an order paid.
- Product prices, shipping, and totals are calculated on the backend from product slugs; browser-supplied amounts are ignored.

## Test mode setup

1. In the Razorpay Dashboard, switch to Test Mode and generate a test Key ID and Key Secret. Test keys use the `rzp_test_` prefix.
2. Set `VITE_RAZORPAY_KEY_ID` to the test Key ID in the frontend environment.
3. Set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` to the matching test values in the backend environment. Keep the secret server-side and out of source control.
4. Restart the backend and rebuild/restart the frontend so each side picks up the test keys. The checkout UI enables UPI and card when the frontend key is present.
5. Place a test order and exercise a successful payment, a failed payment, closing checkout, and retrying. Confirm successful orders show as paid in the admin queue and appear in the customer account. Confirm failed or closed attempts are not accepted as paid.
6. Keep Cash on Delivery available while testing. Razorpay test transactions are simulated and do not move real money.

## Before going live

1. Complete the test cases above and verify the results in Razorpay Test Mode.
2. Configure Razorpay webhook handling for the production deployment and verify the endpoint and webhook signature validation.
3. Set the frontend `VITE_RAZORPAY_KEY_ID` to the Live Key ID, and the backend `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` to the matching Live keys using the hosting provider's secret settings.
4. Set `FRONTEND_ORIGIN` on the backend when the two services use different origins.
5. Run a final low-value live transaction and confirm payment, order status, and settlement in Razorpay before promoting the store.

Test and Live keys are separate. Never use a Live Key Secret in the frontend or commit either mode's secrets to this repository.
