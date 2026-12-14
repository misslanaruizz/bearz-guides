<!-- Labo mission: security -->
# A contact form with no spam and no lost messages: 7 points
1. Validate fields on the server, not only in the browser: a bot does not use your form.
2. Add a hidden trap field (honeypot): if it is filled in, the request comes from a bot.
3. Use a privacy-friendly bot check (e.g. Cloudflare Turnstile) and verify its answer on the server.
4. Limit the number of submissions per IP address per hour.
5. Store every message (database or file) BEFORE sending the email: if the email fails, nothing is lost.
6. Send the visitor an acknowledgement with your response time.
7. Test every month: a real message must arrive, a fake one must be blocked.
