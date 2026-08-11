# Privacy Policy for ArtWeave

**Last updated:** 11 August 2026
**Product:** ArtWeave (Chrome extension)
**Contact:** artweave.extension@outlook.com

This Privacy Policy describes how ArtWeave (“we”, “the extension”, “the app”) handles information when you use the ArtWeave Chrome extension. By installing or using ArtWeave, you agree to this policy.

---

## 1. What ArtWeave is

ArtWeave is a browser extension that helps you save images from the web into a scrapbook folder in **your own Google Drive**. Optional account features (such as Free/Pro plan status) may use a backend account linked to your Google sign-in.

---

## 2. Information we collect and use

### 2.1 Google account and authentication

When you sign in, ArtWeave uses **Google OAuth** (via Supabase Auth and/or Chrome’s identity APIs) so you can:

- Create an ArtWeave account session
- Access Google Drive on your behalf within the scopes you approve

Depending on the flow, this may include:

- Your **Google account email address**
- OAuth tokens needed to keep you signed in and to call Google APIs you authorized

We do **not** receive or store your Google account password.

### 2.2 Google Drive data

With your permission, ArtWeave uses Google Drive (typically the `drive.file` scope) to:

- Create or select scrapbook **folders** you choose
- **Upload** images you explicitly save
- Read metadata needed to show your scrapbook (for example file names, IDs, thumbnails, tags you add through the extension)
- Update or delete files **you** manage through the extension (for example tags or gallery delete)

**Important:** Image files you save are stored in **your Google Drive**, under folders you control. ArtWeave is designed so your scrapbook lives in your Drive—not as a general-purpose cloud gallery we host for you.

### 2.3 Page context when you save

When you save an image, ArtWeave may also store limited context as Drive file metadata or description, such as:

- Source page URL or site hostname
- Page title (when available)
- Save date
- Tags you add

This helps you remember where an image came from. It is stored with the file in Drive (and related extension UI), not used to build advertising profiles.

### 2.4 Account / subscription data (if you use ArtWeave account features)

If you use signed-in account features (for example Free vs Pro), our backend (Supabase) may store:

- User id linked to your auth provider
- Email address associated with the account
- Subscription / Pro status fields (for example whether you are Pro, related billing customer ids if you purchase Pro)

Payment card details, if you subscribe, are processed by **Stripe** (or a similar payment provider). We do not store full card numbers in the extension.

### 2.5 Local device storage

The extension uses Chrome local storage (and related extension storage) for things like:

- Session/auth state needed to stay signed in
- Selected folder ids and preferences (for example overlay on/off)
- Free-tier save quotas and similar product limits
- Queued tag sync work

This data stays on your device except when sent to Google or our backend as needed for the features above.

### 2.6 What we do **not** do

ArtWeave does **not**:

- Sell your personal information
- Use your scrapbook images for advertising
- Train AI models on your Drive scrapbook contents
- Read your entire Google Drive—only files/folders the extension creates or that you open through ArtWeave (within granted OAuth scopes)
- Collect browsing history beyond what is needed for a save you initiate

---

## 3. How we use information

We use the information above only to:

- Provide and improve ArtWeave features (save, gallery, tags, folders, quotas)
- Authenticate you and protect your account
- Process Pro upgrades and manage billing status (if applicable)
- Fix bugs, security issues, and abuse
- Comply with law when required

---

## 4. Legal bases (EEA/UK users)

Where GDPR/UK GDPR applies, we process data based on:

- **Contract** — to provide the extension features you request
- **Legitimate interests** — security, debugging, product integrity
- **Consent** — where required (for example OAuth consent for Google scopes)

You may withdraw consent or disconnect Google access as described below.

---

## 5. Sharing of information

We share data only with:

| Recipient | Why |
|-----------|-----|
| **Google** | Sign-in and Drive APIs you authorize |
| **Supabase** | Auth session and account/profile data for ArtWeave features |
| **Stripe** (if you pay for Pro) | Checkout and subscription billing |
| **Infrastructure providers** | Hosting those services (under their terms) |

We do not sell personal data. We may disclose information if required by law or to protect rights, safety, and security.

---

## 6. Data retention

- **Drive files and folders:** retained until **you** delete them in ArtWeave or Google Drive.
- **Account/profile records:** retained while your account exists or as needed for billing/legal records.
- **Local extension storage:** until you clear site/extension data, uninstall, or sign out (as applicable).
- **Auth tokens:** retained only as needed to keep sessions working; you can revoke access via Google Account permissions.

---

## 7. Your choices and rights

You can:

- **Disconnect Google access** for ArtWeave in your [Google Account third-party connections](https://myaccount.google.com/permissions)
- **Sign out** from the extension (where available)
- **Delete** scrapbook files/folders in Drive or via the gallery (when that feature is available)
- **Uninstall** the extension to stop further collection via ArtWeave
- Request access, correction, or deletion of account data we hold by emailing **artweave.extension@outlook.com**

If you are in the EEA/UK, you may also have rights to object, restrict processing, and lodge a complaint with a supervisory authority.

---

## 8. Children’s privacy

ArtWeave is not directed at children under 13 (or under 16 where that age applies). We do not knowingly collect personal information from children. If you believe a child has used the app, contact us and we will take appropriate steps.

---

## 9. Security

We use industry-standard measures appropriate to a Chrome extension and hosted auth backend (HTTPS, OAuth tokens, limited Drive scopes). No method of transmission or storage is 100% secure. Protect your Google account with a strong password and 2-step verification.

---

## 10. International transfers

Our processors (for example Google, Supabase, Stripe) may process data in the United States or other countries. Where required, they use appropriate safeguards (such as standard contractual clauses) as described in their privacy documentation.

---

## 11. Third-party websites

When you save images from third-party sites, those sites have their own policies. ArtWeave does not control content or practices of sites you browse.

---

## 12. Changes to this policy

We may update this Privacy Policy from time to time. The “Last updated” date at the top will change. Continued use of ArtWeave after updates means you accept the revised policy. Material changes may also be noted on this page or in the Chrome Web Store listing.

---

## 13. Contact

Questions about privacy or this policy:

**Email:** artweave.extension@outlook.com

---

## 14. Google API Services User Data Policy

ArtWeave’s use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Drive data obtained through Google APIs is used only to provide or improve user-facing scrapbook features and is not used for serving advertisements or for unrelated AI model training.

───

2. File: README.md (replace whatever is there)

# ArtWeave — Privacy

Public privacy policy for the **ArtWeave** Chrome extension.

**Privacy policy:** [PRIVACY.md](./PRIVACY.md)

**Contact:** artweave.extension@outlook.com
