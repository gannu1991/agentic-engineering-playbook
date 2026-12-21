# Vendor Code-Ownership & Takeover Audit

If an outside agency or vendor is building your product, settle ownership before the first invoice — and re-check every quarter.

Score each item **Yes (12.5)**, **Partial (6)**, or **No (0)**. Anything under 75 means your company is exposed to vendor lock-in.

## 8-Point Audit

1. **Git repository custody:** Does the live source code sit in a GitHub/GitLab organization owned and billed directly to your company, with your own admin credentials?
2. **Cloud, domains, and DNS:** Are AWS/GCP/Vercel/Railway accounts, domain registrars, and DNS records in your company's legal name and billed to your card?
3. **App store and third-party accounts:** Are Apple App Store Connect, Google Play Console, Stripe, analytics, and email-sending accounts owned by your legal entity?
4. **Contractual IP and pre-existing code schedule:** Does your contract explicitly assign all paid work to your company and list any pre-existing vendor libraries or frameworks in an appendix so nobody can claim ownership of your core product later?
5. **Secrets and database backups:** Does your internal team hold direct access to production environment variables, secret managers, and automated database backups?
6. **Reproducible CI/CD and infra:** Can you build and deploy to staging and production from version-controlled CI/CD and infrastructure-as-code without relying on a vendor developer's laptop?
7. **Current architecture docs and runbooks:** Are setup instructions, architecture boundaries, and incident runbooks accurate enough for a new senior engineer to orient in a day?
8. **The 14-day takeover test:** If you ended the vendor relationship tomorrow, could a different senior team ship a real production change within two weeks using only what you hold today, without calling the old vendor?

---

Want an independent CTO review of your codebase and vendor handoff readiness? [Book a Free 30-Min Strategy Call →](https://kompella.io/call?utm_source=github&utm_medium=oss_playbook&utm_campaign=agentic-engineering-playbook)
