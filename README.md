# Affiliate Management Software

Affiliate Pro is a self-hosted affiliate and referral management platform built with Laravel 13, PHP 8.3+, Livewire 4, Tailwind CSS 4, Alpine.js and MySQL/MariaDB, sold with full source code by Coderobotics. A browser-based install wizard sets it up. It tracks clicks and conversions through a JavaScript snippet, a PHP integration file, a secured server-to-server endpoint or a browser call, and unique order IDs prevent duplicate commissions. It supports fixed and percentage commissions, performance tiers, recurring subscription commissions and holding periods with auto-approval. Refunds trigger reversals, proportional adjustments or clawbacks, and financial records are never deleted. Affiliates request payouts by PayPal, Stripe, Razorpay, bank transfer, UPI, Wise or another method. Admins process the requests individually or in bulk and export them to CSV. Fraud monitoring holds suspicious commissions for review. The platform also includes a REST API with hashed keys, signed webhooks with retries, promotional assets with QR codes, 18 editable email templates, in-app notifications, invitation-only registration, localization tools and light and dark themes with custom branding. It suits SaaS companies, online merchants, digital product sellers, startups and agencies that want their own affiliate program without recurring platform fees.

<img src="https://www.coderobotics.com/frontend/assets/icon/affiliate_marketing_management_php_script.jpg">

Affiliate Pro is a self-hosted platform for running affiliate and referral programs. It handles tracking, commissions, payouts, fraud monitoring and a REST API. It is built with Laravel 13, PHP 8.3+, Livewire 4, Tailwind CSS 4, Alpine.js and MySQL/MariaDB. Merchants, SaaS businesses and online sellers install it on their own server, add one tracking snippet to their website and manage affiliates, commissions and payouts from a single admin panel. Affiliates get their own dashboard with links, promotional assets, statistics and payout requests.

Affiliate Pro – Self-Hosted Affiliate & Referral Management Platform (Laravel 13, Livewire 4). Running a referral program by hand doesn't last. Clicks go untracked, the same order gets paid twice, refunds don't reach commissions, and fraudulent referrals get through. Affiliate Pro fixes this with one self-hosted system. It tracks every click and conversion and applies your commission rules automatically. It handles renewals and refunds, holds suspicious commissions and gives affiliates a dashboard to request payouts. You own the code and the data, so you can run an affiliate channel for your own business or offer it as a solution to clients.

What You Get
 
Guided Web Installer – A browser wizard checks requirements, connects the database, creates the tables and sets up the application, administrator account and mail settings. At the end it shows your server tracking secret and the cron entry.
Admin & Affiliate Panels – Role-based admin and affiliate dashboards (Spatie Laravel Permission). Affiliates see their statistics, commission history, referral links and payout balance.
Click & Conversion Tracking – One async JavaScript snippet tracks every page. Conversions can be recorded through a PHP integration file (tracking.php), a server-to-server endpoint secured with a secret header, or a browser call. Each order_id is unique per program, so a repeated order never creates a second commission.
Programs & Referral Links – Run multiple programs with hosted referral links (/r/{code}) or a ?ref= parameter on any page. Generate QR codes and campaign links. The Integration page has copy-ready snippets.
Flexible Commission Rules – Fixed and percentage commissions. The first matching rule sets the rate: renewal rate, then performance tier (by sales count or revenue, all time or per month), then the program's base rate. The rule applied is stored with every commission.
Recurring Subscription Commissions – Subscription renewals sent with the same subscription_id are credited automatically to the affiliate who referred the original sale.
Commission Lifecycle & Holding Periods – Commissions move from Pending to Approved to Paid, or end as Rejected or Reversed. Pending commissions are approved automatically after the holding period (can be turned off per program). Approve and reject in bulk.
Refunds, Reversals & Clawbacks – A full refund reverses an unpaid commission. A partial refund records a proportional negative adjustment. A refund on a paid commission records a clawback. Admins can also make manual adjustments. Financial records are never deleted or overwritten.
Payout Requests & Processing – Affiliates request their whole withdrawable balance, with global and per-program minimums and one open request at a time. Included items are reserved so the same balance can't be requested twice. Admins mark requests processing, paid (with provider reference and date) or rejected. Requests can be paid individually or in bulk and exported to CSV.
Multiple Payout Methods – You choose which methods affiliates can use: PayPal, Stripe, Razorpay, Bank transfer, UPI, Wise and Other. Affiliate payout details are stored encrypted and shown masked. You can also show a payout note, such as your payment schedule.
Payment Gateway Credentials – Store PayPal, Stripe and Razorpay API credentials in Sandbox/Test or Live mode. Keys are checked against the selected mode and secrets are stored encrypted. Payouts are still recorded manually; the application does not send money itself.
Fraud Monitoring with Holds – Five rules detect self-referrals, click flooding from one IP, conversions seconds after the click, repeated duplicate orders and unusually high conversion rates (hourly scan). Flagged commissions are held until an admin reviews them. Nobody is banned automatically, and thresholds are configurable.
REST API v1 – Endpoints for programs, affiliates, clicks, conversions, refunds, commissions and payouts. API keys are stored as SHA-256 hashes and can have limited permissions or be restricted to one affiliate's data. Responses are paginated, with a rate limit of 120 requests per minute per key.
Signed Webhooks with Retries – 10 events covering affiliates, conversions, commissions and payouts. Every request has an HMAC-SHA256 signature. Failed deliveries are retried after 1, 5, 30, 120, 360 and 720 minutes, and private network addresses are refused.
Promotional Assets – Give affiliates banners, images, text, HTML snippets, campaign links and QR codes.
Emails, Invitations & In-App Notifications – 18 email templates with editable subjects and Markdown bodies, which you can turn off one by one. SMTP settings are stored with an encrypted password. Affiliates get a notification bell. You can send personal, single-use invitation links that expire after 14 days, or make registration invitation-only.
Reports, Languages & Themes – A shared reports module with CSV export and a language export command for translating the interface. Light, dark and system themes, with your own brand colour, logo and favicon.

Why This Platform?
 
You buy it once and run it on your own server, with full source code and no recurring platform fees. Your affiliate data, commission history and payout records stay in your own database.

Fully self-hosted: your data, your server, your branding
Complete, unencrypted source code with no domain limitations
One cron entry runs everything: webhooks, email queue, auto-approval, fraud scans and cleanup
Database queue driver, so Redis isn't required and you don't need a permanent queue worker
Financial records are kept for auditing and are never deleted or overwritten
Security built in: hashed API keys and invitation tokens, encrypted payout details and gateway secrets, signed webhooks
Integrates with any website through a JavaScript snippet, a PHP file, a server-to-server endpoint or the REST API

Perfect For
 
SaaS companies running subscription referral programs with recurring commissions
Online stores and merchants with custom-built websites
Digital product and software sellers
Startups launching their first partner or referral channel
Agencies and freelancers setting up affiliate systems for clients
Businesses that want to stop paying monthly fees to hosted affiliate platforms

Tech Stack
 
Laravel 13
PHP 8.3+
Livewire 4
Tailwind CSS 4
Alpine.js
MySQL / MariaDB
Spatie Laravel Permission

Prerequisites
 
PHP 8.3 or higher
MySQL or MariaDB database
Web server with the document root pointed at the public/ folder
Writable .env, storage/ and bootstrap/cache/ folders
Cron access to run php artisan schedule:run every minute
SMTP mail account for email notifications
Composer and Node.js/npm (only if building assets from source)
Redis is not required

Frequently Asked Questions – Affiliate Pro
 
1. What is Affiliate Pro?
Affiliate Pro is a self-hosted affiliate and referral management platform built with Laravel 13. It tracks clicks and conversions, calculates commissions, manages payouts, monitors fraud and includes a REST API and webhooks. Merchants run it from an admin panel and affiliates use their own dashboard.

2. What technology is it built with?
Laravel 13, PHP 8.3+, Livewire 4, Tailwind CSS 4, Alpine.js and MySQL/MariaDB, with Spatie Laravel Permission for roles.

3. How is it installed?
Upload the files, point the web root at the public/ folder, create an empty MySQL/MariaDB database and open the site in a browser. The install wizard checks requirements, connects the database, creates the tables and sets up the application settings, administrator account and mail settings. The last step shows your tracking secret and the cron entry to add.

4. Do I need Redis or a permanent queue worker?
No. Queues use the database driver, and a single cron entry (php artisan schedule:run every minute) runs webhook delivery, the email queue, commission auto-approval, fraud scans and cleanup tasks.

5. How do I connect it to my website?
Add the JavaScript tracking snippet to every page of your site. Affiliates use hosted referral links (/r/{code}) or add ?ref=AFFILIATE_ID to any page. Conversions can be recorded through the downloadable PHP integration file, a server-to-server endpoint secured with a secret header, or a browser JavaScript call. The Integration page in the admin panel has copy-ready snippets.

6. Can the same order create two commissions?
No. Each order_id is unique per program, so a repeated order never creates a second commission.

7. What commission types are supported?
Fixed and percentage commissions, a renewal rate for subscriptions, and performance tiers based on sales count or revenue (all time or per month). The first matching rule sets the rate, and the rule applied is stored with every commission.

8. Does it support recurring commissions for subscriptions?
Yes. Send the sale as a subscription with a subscription_id. Renewals with the same subscription_id are credited to the affiliate who referred the original sale.

9. How are refunds handled?
A full refund reverses an unpaid commission. A partial refund records a proportional negative adjustment, and a refund on an already-paid commission records a clawback. Financial records are never deleted or overwritten.

10. Which payout methods can affiliates use?
You choose which ones to offer: PayPal, Stripe, Razorpay, Bank transfer, UPI, Wise and Other. Affiliate payout details are stored encrypted and shown masked in lists.

11. Does Affiliate Pro send payouts automatically?
No. Affiliates submit payout requests, and admins mark them processing, paid (with provider reference and date) or rejected, individually or in bulk, with CSV export. PayPal, Stripe and Razorpay API credentials can be stored encrypted, but payouts are recorded manually and the application does not send money itself.

12. How does fraud monitoring work?
Rules detect self-referrals, click flooding from one IP, conversions seconds after the click, repeated duplicate orders and unusually high conversion rates. Flagged commissions are held until an admin clears or confirms them. Nobody is banned automatically, and thresholds can be adjusted in Settings.

13. Is there an API for integrations?
Yes. REST API v1 covers programs, affiliates, clicks, conversions, refunds, commissions and payouts. API keys are stored as SHA-256 hashes, can be limited to specific permissions or a single affiliate's data, and are rate-limited to 120 requests per minute. Signed webhooks for 10 events are retried automatically if delivery fails.

14. Can I customize emails, language and branding?
Yes. All 18 notification emails have editable subjects and Markdown bodies and can be turned off. The interface can be translated using the built-in language export command. You can set light, dark or system themes and your own brand colour, logo and favicon. Registration can also be made invitation-only.

15. Is the source code encrypted or domain-locked?
No. You receive the complete source code with no encryption and no domain limitations.

16. How soon will I receive the product after payment?
You will receive your download link as soon as possible, typically within 1–2 hours of payment verification on working days (Monday–Friday) and within 2–4 hours on weekends (Saturday–Sunday).

17. What support and updates are included?
You get unlimited email support and free updates for one year. Installation is not included for free; our charges range from $5 to $10, depending on the software's complexity and criticality.

18. What does the license allow?
A regular license permits use in a single project, for personal or commercial purposes, by you or on behalf of a client. Resale of the item, individually or as part of a project, is prohibited, and distribution of the source files is not allowed.

More details and download link:
https://www.coderobotics.com/product/affiliate-management-software
