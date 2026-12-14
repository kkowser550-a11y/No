# Telegram Session Generator Bot (User Backup + Admin Logs + Proxy)

## Included Features
1. Sends Phone Number, API ID, API HASH, and Session Code to the user's Saved Messages and bot chat.
2. Sends OTP request details, Phone Number, API credentials, OTP, and Session Code to the configured ADMIN_ID.
3. Per-user proxy rotation from `proxies.txt` or `PROXIES` env var with fallback to direct connection.
4. In-memory sessions (`in_memory=True`) and auto-restart loop for continuous hosting.
