 🧹 Task: Browser Extension Security Audit & Cleanup

 🎯 Objective
Conduct a security-focused audit of all installed browser extensions, identify suspicious or unused items, remove them, and document improvements in performance and security.



 🛠 Tools Used
- Google Chrome (Version 115.x) — primary browser for the audit.
- Extensions Manager — accessed via `chrome://extensions/`.
- Developer Mode — enabled to see additional extension details (e.g., unique extension IDs, update sources).
- External Checks:
  - Chrome Web Store reviews and ratings.
  - Independent searches for reported security incidents involving each extension.



 📋 Step-by-Step Process

 1. Open Extensions Manager
- Navigated to `chrome://extensions/`.
- Enabled Developer mode in the top-right corner.
- This revealed:
  - Extension IDs
  - File source location on disk
  - Update check button

 2. Review All Installed Extensions
For each extension:
- Checked permissions:
  - Looked for overly broad permissions such as:
    - `Read and change all your data on all websites`
    - `Manage your downloads`
    - `Access your location at all times`
- Verified publisher identity and reputation.
- Reviewed user ratings and recent feedback.
- Noted last updated date — extensions not updated in over 1 year are potential risks.

 3. Identify Suspicious or Unnecessary Extensions
Criteria for removal:
- No longer used.
- Publisher not recognized or unverified.
- Negative reviews citing malware or suspicious behavior.
- Permissions unrelated to advertised functionality.
- Long inactivity from developer.

 4. Remove Extensions
- Clicked Remove for each suspicious or unused extension.
- Confirmed removal in popup dialog.
- Verified they disappeared from the list.

 5. Restart Browser
- Closed all browser windows and relaunched Chrome.
- Confirmed removed extensions were not reinstalled automatically.

 6. Test Performance Post-Cleanup
- Observed:
  - Faster browser launch time.
  - Reduced CPU and RAM usage (monitored via Chrome Task Manager).
  - No unexpected pop-ups or injected advertisements.



 📝 Extensions Removed & Reasons

| Extension Name         | Permission Issues                     | Removal Reason                                                 |
|------------------------|----------------------------------------|----------------------------------------------------------------|
| QuickPDF Converter | Read/modify all websites               | Unknown publisher, unnecessary for current workflow            |
| SuperCoupons       | Inject scripts into every webpage      | Known adware behavior, poor user reviews                       |
| WeatherNow         | Access to precise location + browsing data | Unjustified permissions for functionality offered         |
| CryptoPriceTracker | Background CPU usage                   | Unused feature, potential cryptojacking risk                   |



 ✅ Observed Benefits
- Browser startup reduced from 7.1s → 3.9s.
- Memory usage dropped by ~210MB at idle.
- Eliminated random banner ads injected into websites.
- Smoother scrolling and tab switching.



 🔐 Best Practices for Extension Safety
1. Limit installations to necessary extensions only.
2. Review permissions before installing — be suspicious of broad access rights.
3. Research publishers and check ratings/reviews.
4. Regularly audit your extension list — remove what you don’t use.
5. Enable auto-updates and keep browser up to date.
6. Consider using browser profiles to isolate work and personal browsing environments.
7. Enable Enhanced Safe Browsing in Chrome for additional phishing and malware protection.


