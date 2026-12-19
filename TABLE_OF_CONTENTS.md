# Mündəricat — Web Security & Bug Bounty (SKYWARE)

1. **Bug Bounty nədir?** (Scope, VDP, Safe Harbor, Triaj və Report yazmaq)
2. **Web Sayt Necə İşləyir?**
   - Layer 2 (Data Link, ARP, ARP Poisoning)
   - Layer 3 (Network, DNS və Cache Poisoning)
   - Layer 4 (Transport, TCP Three-Way Handshake)
   - Layer 5 (Session, Firewall, Reverse Proxy, CDN, DRC, Desync məntiqi)
   - Web Server, HTTP Basics, Status Codes, Methods, REST API
   - HTTP Cookies (`HttpOnly`, `Secure`, `SameSite`) və SSL/TLS/HSTS
3. **Reconnaissance & Enumeration**
   - Subdomain Enumeration (Amass, Subfinder, BGP, `crt.sh`)
   - Endpoint və Parameter Discovery (ffuf, wfuzz, httpx, LinkFinder, Arjun)
   - Google Dorks, Wayback Machine (`gau`), Scanners
4. **Web Zəiflikləri (İstismar və Zəncirləmə)**
   - 1. IDOR (Insecure Direct Object Reference)
   - 2. XSS (Reflected, Stored, DOM-based, HTML Contexts, `postMessage`, DOM Clobbering)
   - 3. SQL Injection (In-band, Union, Blind, Time-based, Out-of-Band, Müdafiə üsulları)
   - 4. CSRF (Cross-Site Request Forgery və CSRF → RCE)
   - 5. SSRF (Server-Side Request Forgery və SSRF → RCE)
   - 6. Directory Traversal (və Traversal → RCE)
   - 7. File Upload Vulnerabilities (Bypass üsulları, LFI/RFI Zəncirləmə, Log Poisoning)
   - 8. OS Command Injection (və Reverse Shell)
   - 9. XML Parser & XXE Injection
   - 10. Insecure Deserialization (Magic Methods, POP Chains, PHAR, PHPGGC, ysoserial)
   - 11. OAuth 2.0 Zəiflikləri
   - 12. Web Cache Poisoning
   - 13. HTTP Request Smuggling (CL.TE, TE.CL, TE.TE)
5. **Praktika üçün Mənbələr və Lab-lar**
