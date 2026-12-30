# Delhivery shipping operations

## Recommended launch workflow

Use Delhivery One to book and manage shipments manually while order volume is small. CalmFlex already has an admin order desk for fulfillment status and tracking details; it does not yet create Delhivery shipments or fetch tracking updates automatically.

1. In CalmFlex Admin, review the new order. Accept a COD order, or accept an online order only after its payment is marked paid.
2. Create the shipment in Delhivery One using the customer's delivery details and the correct COD or prepaid mode. Use the CalmFlex order reference as your reference where Delhivery allows it.
3. Generate the label and arrange pickup in Delhivery One. Check that the destination PIN is serviceable and that the parcel weight, dimensions, declared value, and COD amount are correct.
4. In CalmFlex Admin, set the order to **Packing**, enter **Delhivery** as the courier and paste the AWB/waybill into **Tracking number**, then save.
5. When the parcel is handed over, set the order to **Dispatched** and save. The customer account will show the courier, AWB, and a link to Delhivery's tracking page.
6. Update the order to **Delivered** after Delhivery confirms delivery. Handle failed attempts, returns, cancellations, and refunds in Delhivery One and your business process; the CalmFlex app does not automate those actions.

Keep the AWB on the matching CalmFlex order. Use a consistent reference format, such as the full CalmFlex order ID, to reconcile orders across both systems.

## Automatic integration later

When manual booking becomes time-consuming, connect Delhivery's B2C APIs from the backend. A practical first integration would check PIN-code serviceability, create a shipment, save the returned AWB, generate a label, and receive scan updates through Delhivery's webhook. Keep the Delhivery API token on the server, authenticate and validate incoming webhook requests, and make webhook processing safe to retry.

Delhivery requires account-specific API access and setup. Confirm your pickup location, API token, staging access, serviceability coverage, and webhook onboarding with Delhivery before building or enabling the automated flow. The tracking API can look up a shipment by waybill or order reference; the official customer-facing tracking page is [Delhivery Tracking](https://www.delhivery.com/tracking).

Razorpay Test Mode and Delhivery staging are separate. A simulated Razorpay payment does not create a real shipment. Use Delhivery staging credentials for integration tests, and keep live shipment creation disabled until you intentionally enable it.
