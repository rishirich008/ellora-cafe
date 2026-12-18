# Ellora Café: Scan, Order & Pay (demo)

Self-service ordering demo. Customers scan the QR, choose from the menu, pay by UPI (or choose cash at the counter) and get a token number on a printed slip.

- Customer menu: `/`
- Counter dashboard: `/#counter` (cash orders, day report, CSV)
- New counter order (walk-in, cash or UPI): `/#pos`
- QR poster: `/#qr`

Payments are simulated in this demo. For the demo, orders sync live between phones and the dashboard through a public MQTT broker (broker.hivemq.com); a real launch needs a private backend.
