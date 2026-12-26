### 1. System Overview

**TruCheck** is a proactive browser security extension that provides real-time protection against phishing attempts, typosquatting, and credential theft. Every visited site is analyzed locally and via reputation APIs to assign an instant **Trust Score (0–100)**, backed by an intent-aware Login Shield that warns or blurs sensitive credential inputs on high-risk pages.

### 2. 10-Point Defense Matrix

1. **SSL/TLS Certificate Validation:** Verifies encryption strength and issuer legitimacy.
2. **Domain Age Analysis:** Flags newly registered domains commonly used in phishing.
3. **Typosquatting Detection:** Identifies domains mimicking well-known brands.
4. **TLD Reputation Check:** Monitors high-risk top-level domains.
5. **URL Entropy Analysis:** Detects randomly generated or obfuscated URLs.
6. **Suspicious Pattern Matching:** Scans for known phishing URL structures.
7. **Urgency Keyword Detection:** Flags manipulative social-engineering copy.
8. **Sensitive Input Detection:** Monitors for unexpected credential/login forms.
9. **Favicon Analysis:** Matches site icons against known brand trademarks.
10. **Financial Context Awareness:** Applies extra scrutiny on banking and payment flows.

### 3. Trust Score Scale

| Score Range | Risk Level | Guidance |
| --- | --- | --- |
| **80 – 100** | Safe (Green) | Site appears legitimate and safe to browse |
| **50 – 79** | Caution (Yellow) | Exercise caution and verify the domain URL |
| **30 – 49** | High Risk (Orange) | Avoid entering credentials or sensitive data |
| **0 – 29** | Extreme Danger (Red) | Active phishing/threat indicators detected; leave immediately |

### 4. Technology Stack

| Layer | Choice |
| --- | --- |
| Extension Core | Vanilla JavaScript, HTML5, CSS3, Chrome Extensions API |
| Security APIs | Google Safe Browsing, Have I Been Pwned (HIBP), WHOIS API |
| Auth & Billing (Phases II–III) | Email/Password + Google OAuth 2.0, Razorpay |

### 5. Privacy & Security Architecture

- **No Browsing History Stored:** All heuristic analysis executes locally in the browser.
- **Zero Tracking Pixels:** No behavioral tracking or third-party telemetry.
- **Anonymized Lookups:** Only hostnames are sent for external reputation checks.
- **Encrypted Storage:** Credentials for breach-monitoring tiers are bcrypt-hashed.

### 6. Multi-Phase Roadmap

- **Phase I (Core):** Real-time Trust Score popup, 10-point defense matrix, and Login Shield.
- **Phase II (Family Shield):** Hourly automated HIBP breach monitoring for up to 4 family accounts with SMS/email alerts.
- **Phase III (Enterprise):** Fleet monitoring for 1,000+ accounts, custom security policies, and analytics.
