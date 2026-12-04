XAUUSD iPhone Scalper — prototype

This is a mobile dashboard prototype, not a connected trading bot.
It does NOT connect to Vantage, receive live prices, or execute orders.
The START AUTO TRADING control is intentionally disabled.

To use as an iPhone home-screen web app:
1. Host this folder on an HTTPS static hosting service.
2. Open its HTTPS address in Safari on iPhone.
3. Tap Share -> Add to Home Screen.

To enable real automatic MT5 demo trading, a separate trusted execution
service is required. It must connect to MT5, authenticate with Vantage demo,
validate symbol/contract specifications, enforce 1% risk and loss limits,
and report execution status back to this app. Never put broker passwords
or MT5 credentials in this frontend.
