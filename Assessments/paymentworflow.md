Payment Gateway Integration
Typical payment flow in a mobile app:
1. User clicks Pay.
2. App sends order details to backend.
3. Backend creates a payment order with the payment provider.
4. App opens the payment checkout.
5. Payment provider processes payment.
6. Backend verifies payment status.
7. App displays success or failure.

Important security point: Never store secret payment gateway keys inside the mobile app. Keep them on the backend.