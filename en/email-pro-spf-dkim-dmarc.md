<!-- Labo mission: domain and mail -->
# Business email that lands in the inbox: SPF, DKIM, DMARC in 8 steps
1. Use an address on your own domain (contact@yourdomain.com): free addresses look less serious and land in spam more often.
2. SPF: a single TXT record starting with v=spf1 that lists the services sending for you (mail host, sending tool), ending with ~all.
3. Never create two SPF records: merge them, otherwise both are ignored.
4. DKIM: turn on signing at your mail provider and publish the key it gives you (TXT or CNAME record).
5. DMARC: add a _dmarc TXT record with v=DMARC1; p=none; rua=mailto:your-address to receive reports without blocking anything.
6. Send yourself a message to a Gmail inbox and open "Show original": SPF, DKIM and DMARC must say PASS.
7. After two weeks of clean reports, move DMARC to p=quarantine.
8. Keep your DNS records in a tracking file: they are the first thing to break when you change hosts.
