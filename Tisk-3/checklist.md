# ✅ Phishing Email Identification Checklist & Sample Audit

## 🔍 6-Point Verification Checklist
1. **Check the Sender Domain:** Verify the exact domain after `@` (e.g., `hdfcbank.com` vs. `hdfc-kyc-update99.in`).
2. **Watch for Artificial Urgency:** Treat countdown threats (*"account suspended in 3 hours"*) as immediate red flags.
3. **Inspect Links Before Clicking:** Hover over buttons/links to preview the real destination URL and avoid unencrypted `http://` or shortened links.
4. **Look at the Greeting:** Legitimate services typically use your registered name instead of *"Dear Valued Customer"*.
5. **Never Share Credentials via Email:** Banks and IT teams never ask for passwords, PINs, CVVs, or OTPs over email.
6. **Verify Attachments:** Do not open unexpected `.zip`, `.exe`, `.html`, or macro-enabled Office files.

---

## 🧪 Summary of Analysed Email Samples

| Sample | Sender & Subject | Key Indicators Marked | Verdict |
| :--- | :--- | :--- | :--- |
| **1. Fake Bank KYC Alert** | `alerts@hdfc-kyc-update99.in`<br>*URGENT: Your bank account will be suspended today!* | Spoofed domain, 3-hour panic deadline, `bit.ly` masked link, generic greeting | **Phishing** |
| **2. Fake IT Password Expiry** | `admin@company-support-desk.org`<br>*Action Required: Office 365 Password Expires in 30 Mins* | Lookalike URL (`login-microsoft-auth.xyz`), external `.org` domain, 30-min urgency | **Phishing** |
| **3. Fake Courier Customs Fee** | `dispatch@parcel-fee-india.com`<br>*Package #IN88492 Held at Distribution Warehouse* | Fake domain (`parcel-fee-india.com`), unencrypted `http://`, ₹25 card-harvesting bait | **Phishing** |
| **4. Legitimate GitHub Alert** | `noreply@github.com`<br>*[GitHub] A new SSH key was added to your account* | Official `@github.com` domain, personalised greeting, direct HTTPS link, calm tone | **Legitimate** |
