# MeraDhan - API List with Use Cases

## 1. Bonds APIs

Manage bond listings - search, filter, view ongoing/upcoming deals. CRM admins can create and update bond data. Public users can browse and search bonds by ISIN.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/bonds/ongoing-deals` | Public | Fetch all currently active/ongoing bond deals for homepage display |
| 2 | GET | `/api/bonds/latest` | Public | Get the most recently added bonds for "New Arrivals" section |
| 3 | GET | `/api/latest` | Public | Alternate endpoint to fetch latest bonds |
| 4 | GET | `/api/bonds/search` | Public | Search bonds by name, ISIN, or keywords |
| 5 | GET | `/api/bonds/upcoming` | Public | List bonds that are upcoming/not yet open for subscription |
| 6 | POST | `/api/bonds/listed/filter` | Public | Filter listed bonds by criteria (rating, tenure, yield, etc.) |
| 7 | GET | `/api/bonds/:isin` | Public | Get detailed information for a specific bond by its ISIN code |
| 8 | POST | `/api/bonds` | CRM | Create a new bond listing in the system |
| 9 | PUT | `/api/bonds/:isin` | CRM | Update an existing bond's details (price, availability, etc.) |

## 2. CRM Auth APIs

CRM staff login/logout using OTP-based authentication. Verify OTP, manage sessions for admin panel access.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/auth/login-with-otp` | Public (rate limited) | CRM staff requests login OTP sent to their registered email |
| 2 | POST | `/api/auth/verify-otp` | Public (rate limited) | Verify the OTP to complete CRM login and create session |
| 3 | ALL | `/api/auth/logout` | Public | Destroy CRM session and log out the staff user |
| 4 | ALL | `/api/session` | CRM | Check current session validity and get logged-in user details |

## 3. Customer Auth APIs

End-user registration and login flow - signup with email/mobile OTP verification, sign-in with password or OTP, forgot/reset password, email verification, and logout.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | ALL | `/api/customer/session` | USER | Check if customer is logged in and get their session details |
| 2 | POST | `/api/auth/customer/send-signup-mobile-verify` | Public (rate limited) | Send OTP to mobile number during signup for verification |
| 3 | POST | `/api/auth/customer/send-signup-email-verify` | Public (rate limited) | Send OTP to email during signup for verification |
| 4 | POST | `/api/auth/customer/verify-signup-otp` | Public (rate limited) | Verify the OTP submitted during signup process |
| 5 | POST | `/api/auth/customer/signup-with-credentials` | Public (rate limited) | Complete registration with email, mobile, and password |
| 6 | POST | `/api/auth/customer/signin/request` | Public (rate limited) | Initiate sign-in - checks if user exists and returns available login methods |
| 7 | POST | `/api/auth/customer/signin/with-password` | Public (rate limited) | Sign in using email/mobile and password |
| 8 | POST | `/api/auth/customer/signin/send-otp` | Public (rate limited) | Request OTP for passwordless sign-in |
| 9 | POST | `/api/auth/customer/signin/with-otp` | Public (rate limited) | Complete sign-in by verifying OTP |
| 10 | ALL | `/api/auth/customer/logout` | Public | Log out customer and destroy their session |
| 11 | POST | `/api/auth/customer/send-forget-password` | Public (rate limited) | Send password reset link/OTP to registered email |
| 12 | POST | `/api/auth/customer/reset-password` | Public (rate limited) | Reset password using the token from email |
| 13 | GET | `/api/auth/customer/send-verify-email` | USER (rate limited) | Resend email verification link to logged-in user |
| 14 | GET | `/api/auth/customer/verify-email` | Public | Verify email address via token from verification link |
| 15 | POST | `/api/auth/customer/resend-email-verification` | Public (rate limited) | Resend verification email for unverified accounts |

## 4. CRM Customers APIs

CRM staff manage customer records - list/filter customers, view full profile, create new customers, update details. Super admins can soft-delete or permanently delete customers.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/customers` | CRM | List and filter all customers with search, pagination, and sorting |
| 2 | GET | `/api/crm/customer/:customerId` | CRM, USER | Get complete customer profile including KYC status, orders, and accounts |
| 3 | POST | `/api/crm/customer` | CRM | Manually create a new customer record from CRM panel |
| 4 | PATCH | `/api/crm/customer/:customerId` | CRM | Update customer details (name, email, status, etc.) |
| 5 | DELETE | `/api/crm/customer/:customerId` | SUPER_ADMIN | Soft-delete a customer (moves to trash, can be restored) |
| 6 | DELETE | `/api/crm/customer/force/:customerId` | SUPER_ADMIN | Permanently delete a customer and all related data |

## 5. CRM Dashboard APIs

Dashboard analytics for CRM panel - shows summary metrics and sales performance charts.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/dashboard/summary` | CRM Roles | Get dashboard summary (total customers, leads, orders, revenue) |
| 2 | GET | `/api/crm/dashboard/sales-performance` | CRM Roles | Get sales performance data with current vs previous period comparison |

## 6. CRM Leads APIs

Lead management for sales team - create, view, update, delete leads with filtering and analytics.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/leads` | CRM | List and filter all leads with search and pagination |
| 2 | POST | `/api/crm/lead` | CRM | Create a new lead from enquiry or manual entry |
| 3 | GET | `/api/crm/leads/summary` | CRM | Get lead source summary (website, referral, etc.) for analytics |
| 4 | GET | `/api/crm/lead/:leadId` | CRM | View detailed information of a specific lead |
| 5 | PUT | `/api/crm/lead/:leadId` | CRM | Update lead details, status, or assigned salesperson |
| 6 | DELETE | `/api/crm/lead/:leadId` | CRM | Delete a lead record |

## 7. Leads Follow-Up APIs

Track follow-up notes on leads - CRM staff can log interactions to track sales conversations.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/crm/lead/followup/:leadId` | CRM | Add a new follow-up note (call, email, meeting) for a lead |
| 2 | GET | `/api/crm/lead/followup/:leadId` | CRM | Get all follow-up notes/history for a specific lead |
| 3 | PUT | `/api/crm/lead/followup/:id` | CRM | Edit an existing follow-up note |
| 4 | DELETE | `/api/crm/lead/followup/:id` | CRM | Delete a follow-up note |

## 8. CRM Partnership APIs

Manage partnership/channel partner records - CRUD operations with filtering.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/partnerships` | CRM | List and filter all partnership records |
| 2 | POST | `/api/crm/partnership` | CRM | Create a new partnership record |
| 3 | GET | `/api/crm/partnership/:partnershipId` | CRM | View details of a specific partnership |
| 4 | PUT | `/api/crm/partnership/:partnershipId` | CRM | Update partnership details or status |
| 5 | DELETE | `/api/crm/partnership/:partnershipId` | CRM | Delete a partnership record |

## 9. Partnership Follow-Up APIs

Track follow-up notes on partnerships - log interactions with channel partners.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/crm/partnership/followup/:partnershipId` | CRM | Add a follow-up note for a partnership |
| 2 | GET | `/api/crm/partnership/followup/:partnershipId` | CRM | Get all follow-up history for a partnership |
| 3 | PUT | `/api/crm/partnership/followup/:id` | CRM | Edit an existing follow-up note |
| 4 | DELETE | `/api/crm/partnership/followup/:id` | CRM | Delete a follow-up note |

## 10. CRM Orders APIs

CRM staff view and manage customer bond orders.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/orders/all` | CRM | List all customer orders with filters (status, date, customer) |
| 2 | GET | `/api/crm/orders/:id` | CRM | View full details of a specific order |
| 3 | PATCH | `/api/crm/orders/:id/status` | CRM | Update order status (approve, reject, process, complete) |

## 11. CRM Users APIs

Manage CRM staff accounts - create users, assign roles, view profiles.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/crm/user` | CRM Roles | Create a new CRM staff user account |
| 2 | GET | `/api/crm/user/:id` | CRM Roles | View a specific CRM user's profile and role |
| 3 | PATCH | `/api/crm/user/:id` | SUPER_ADMIN | Update user role, permissions, or status |
| 4 | DELETE | `/api/crm/user/:id` | SUPER_ADMIN | Delete a CRM user account |
| 5 | GET | `/api/crm/users` | CRM Roles | List all CRM users with filters |
| 6 | GET | `/api/crm/users/summary` | CRM Roles | Get user count summary grouped by role |

## 12. CRM Audit Logs APIs

Track CRM staff activity for security monitoring and compliance.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/auditlogs/crm/page-tracking/start` | CRM | Log when a CRM user starts viewing a page |
| 2 | POST | `/api/auditlogs/crm/page-tracking/end/:pageId` | CRM | Log when a CRM user leaves a page (tracks duration) |
| 3 | POST | `/api/auditlogs/crm/page-tracking/update/:pageId` | CRM | Update page tracking data (scroll, interactions) |
| 4 | GET | `/api/auditlogs/crm/login-logs` | CRM | View CRM login history (who logged in, when, IP address) |
| 5 | GET | `/api/auditlogs/crm/activity-logs` | CRM | View CRM activity logs (actions performed by staff) |
| 6 | GET | `/api/auditlogs/crm/session-logs` | CRM | View CRM session logs with page views per session |
| 7 | ALL | `/api/crm/tracking` | CRM | Create CRM tracking entry for user activity |
| 8 | ALL | `/api/auditlogs/crm/close-session/:userId` | Public | Close/clear a CRM user's tracking session on logout |
| 9 | ALL | `/api/crm/tracking/revalidate` | CRM | Revalidate and refresh CRM tracking session |
| 10 | GET | `/api/crm/tracking/list` | CRM | Get list of all CRM tracking records |
| 11 | GET | `/api/crm/tracking/group` | CRM | Get CRM tracking data grouped by user/session |
| 12 | GET | `/api/crm/tracking/group/auth` | CRM | Get tracking data for authenticated CRM users |
| 13 | GET | `/api/crm/tracking/group/unknown` | CRM | Get tracking data for unknown/unidentified sessions |
| 14 | GET | `/api/crm/tracking/users` | CRM | Get list of CRM users with tracking data |

## 13. Meradhan (Customer) Audit Logs APIs

Track customer website activity - page tracking, login monitoring, and analytics.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/auditlogs/meradhan/tracing/init` | USER, CRM | Initialize a new tracking session for a website visitor |
| 2 | POST | `/api/auditlogs/meradhan/page-tracking/start` | USER, CRM | Log when a user starts viewing a page |
| 3 | POST | `/api/auditlogs/meradhan/page-tracking/end/:pageId` | USER, CRM | Log when a user leaves a page |
| 4 | POST | `/api/auditlogs/meradhan/page-tracking/update/:pageId` | USER, CRM | Update page tracking (scroll depth, time on page) |
| 5 | GET | `/api/auditlogs/meradhan/activity-logs` | USER, CRM | View user activity logs (actions taken on website) |
| 6 | GET | `/api/auditlogs/meradhan/login-logs` | USER, CRM | View customer login history |
| 7 | GET | `/api/auditlogs/meradhan/session-logs` | USER, CRM | View customer session logs with page views |
| 8 | POST | `/api/auditlogs/meradhan/create/activity` | USER | Create a manual activity log entry (e.g., button clicks) |
| 9 | ALL | `/api/web/tracking` | CRM, USER | Create web tracking entry for customer site visits |
| 10 | ALL | `/api/web/tracking/revalidate` | CRM, USER | Revalidate web tracking session |
| 11 | GET | `/api/web/tracking/list` | CRM | Get all web tracking records (admin view) |
| 12 | GET | `/api/web/tracking/group` | CRM | Get web tracking grouped by session |
| 13 | GET | `/api/web/tracking/group/auth` | CRM | Get tracking for authenticated website users |
| 14 | GET | `/api/web/tracking/group/unknown` | CRM | Get tracking for anonymous/guest visitors |

## 14. Customer KYC APIs

Full KYC onboarding flow - PAN, Aadhaar, selfie, signature, bank, demat verification, e-sign, and KYC data management.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/customer/kyc/pan/info-verify` | USER | Verify PAN details (name, DOB) before initiating full PAN verification |
| 2 | POST | `/api/customer/kyc/pan/request` | USER | Initiate PAN card verification request via KYC provider |
| 3 | GET | `/api/customer/kyc/pan/response/:kid` | USER | Check PAN verification result using request ID |
| 4 | POST | `/api/customer/kyc/aadhaar/request` | USER | Initiate Aadhaar verification (DigiLocker/OKYC flow) |
| 5 | POST | `/api/customer/kyc/selfie/request` | USER | Upload selfie for face-match verification against PAN/Aadhaar photo |
| 6 | GET | `/api/customer/kyc/selfie/response/:kid` | USER | Check selfie verification result |
| 7 | POST | `/api/customer/kyc/sign/request` | USER | Upload signature image for verification |
| 8 | GET | `/api/customer/kyc/sign/response/:kid` | USER | Check signature verification result |
| 9 | GET | `/api/bank/:ifsc` | Public | Lookup bank details (name, branch, address) by IFSC code |
| 10 | POST | `/api/customer/kyc/bank/verify` | USER | Verify bank account via penny drop (small deposit verification) |
| 11 | POST | `/api/customer/kyc/demat/submit` | USER | Submit demat account details (DP ID, client ID) |
| 12 | POST | `/api/customer/kyc/esign/request` | USER | Generate e-sign request for KYC document signing |
| 13 | GET | `/api/customer/kyc/esign/verify/:doc` | USER | Verify e-sign completion and get signed document |
| 14 | GET | `/api/customer/kyc/store/get` | USER | Get current KYC data/progress for logged-in customer |
| 15 | POST | `/api/customer/kyc/store/:step` | USER | Save KYC data for a specific step (personal, address, etc.) |
| 16 | GET | `/api/customer/kyc/level/:customerId` | CRM, USER | Get KYC completion level (basic, intermediate, full) |
| 17 | POST | `/api/customer/kyc/audit-log/:customerId` | USER | Add an audit log entry for KYC step changes |
| 18 | POST | `/api/customer/kyc/current-step/:customerId` | USER | Set the current active KYC step for a customer |
| 19 | GET | `/api/customer/kyc/download-pdf/:id` | CRM, USER | Download KYC application PDF document |
| 20 | GET | `/api/crm/kyc/store/get/:customerId` | ADMIN, SUPER_ADMIN | CRM admin views a customer's full KYC data |
| 21 | GET | `/api/crm/kyc/kra/get/:customerId` | ADMIN, SUPER_ADMIN | CRM admin views a customer's KRA registration data |

## 15. Customer Order APIs

End-user bond purchase flow - preview, pay, cancel, track, and download orders.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/customer/order/preview` | USER | Preview order with calculated pricing (amount, fees, taxes) |
| 2 | POST | `/api/customer/order/pay` | USER | Create order and initiate payment (generates payment link) |
| 3 | POST | `/api/customer/order/cancel/:orderId` | USER | Cancel a pending/unpaid order |
| 4 | POST | `/api/customer/order/status/:orderId` | USER | Update order status after payment completion |
| 5 | GET | `/api/customer/order/history` | USER | Get list of all past and current orders |
| 6 | ALL | `/api/customer/order/pdf` | USER | Download order confirmation/receipt as PDF |
| 7 | POST | `/api/customer/order/log` | USER | Add a log entry to track order events/timeline |

## 16. Customer Payment APIs

Payment gateway webhook for processing payment callbacks.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/customer/payment/webhook` | Public | Receive payment status callback from payment gateway (success/failure) |

## 17. Customer Profile APIs

Customer account management - mobile, bank accounts, demat accounts, and risk profile.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/auth/customer/profile/mobile` | USER | Request to update mobile number |
| 2 | POST | `/api/auth/customer/profile/mobile/send-otp` | USER | Send OTP to new mobile number for verification |
| 3 | POST | `/api/auth/customer/profile/mobile/verify` | USER | Verify OTP and update mobile number |
| 4 | POST | `/api/auth/customer/profile/whatsapp` | USER | Enable/disable WhatsApp communication preference |
| 5 | POST | `/api/auth/customer/profile/bank-account` | USER | Add a new bank account to profile |
| 6 | DELETE | `/api/auth/customer/profile/bank-account/:bankAccountId` | USER | Remove a bank account from profile |
| 7 | POST | `/api/auth/customer/profile/bank-account/primary/:bankAccountId` | USER | Set a bank account as primary for transactions |
| 8 | POST | `/api/auth/customer/profile/demat-account` | USER | Add a new demat account to profile |
| 9 | DELETE | `/api/auth/customer/profile/demat-account/:dematAccountId` | USER | Remove a demat account from profile |
| 10 | POST | `/api/auth/customer/profile/demat-account/primary/:dematAccountId` | USER | Set a demat account as primary for bond holding |
| 11 | POST | `/api/auth/customer/profile/risk-profile` | USER | Save risk profile questionnaire answers for suitability |

## 18. Customer Watchlist APIs

Personalized watchlist - add/remove bonds and issuer notes for quick tracking.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/watchlist/bonds` | USER | Get customer's saved bonds watchlist |
| 2 | GET | `/api/watchlist/bonds/manage` | USER | Add or remove a bond from watchlist (toggle) |
| 3 | GET | `/api/watchlist/issuer` | USER | Get customer's saved issuer notes watchlist |
| 4 | GET | `/api/watchlist/issuer/manage` | USER | Add or remove an issuer note from watchlist (toggle) |

## 19. Customer Bonds APIs

View purchased bonds portfolio.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/customer/bonds` | USER | Get list of bonds the customer has purchased/holds |

## 20. Trash APIs

Recycle bin for deleted customers - restore or permanently delete.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/trash/customers` | CRM | List all soft-deleted customers in trash |
| 2 | POST | `/api/trash/customers/:customerId/restore` | CRM | Restore a soft-deleted customer back to active |
| 3 | DELETE | `/api/trash/customers/:customerId` | SUPER_ADMIN | Permanently delete a customer from trash |

## 21. RFQ (NSE) APIs

NSE Request for Quote trading - core bond trading workflow via NSE platform.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/rfq/nse/find` | CRM | List/search all RFQ requests with filters |
| 2 | GET | `/api/crm/rfq/nse/find/:number` | CRM | Get details of a specific RFQ by number |
| 3 | POST | `/api/crm/rfq/nse/add-isin` | CRM | Add an ISIN (bond) to create a new RFQ request |
| 4 | POST | `/api/crm/rfq/nse/negotiate/accept` | CRM | Accept a negotiation quote from counterparty |
| 5 | POST | `/api/crm/rfq/nse/negotiations` | CRM | Get all ongoing negotiations for RFQ deals |
| 6 | POST | `/api/crm/rfq/nse/deal/propose` | CRM | Propose a deal with price/quantity to counterparty |
| 7 | POST | `/api/crm/rfq/nse/negotiate/terminate` | CRM | Terminate/cancel an ongoing negotiation |
| 8 | POST | `/api/crm/rfq/nse/deal/accept-reject` | CRM | Accept or reject a proposed deal |
| 9 | POST | `/api/crm/rfq/nse/dealamend/all` | CRM | Get all deal amendments (price/quantity changes) |
| 10 | POST | `/api/crm/rfq/nse/settle/orders` | CRM | Get all settled/completed orders from RFQ deals |

## 22. CBRICS Participants APIs

Fetch trading participants for counterparty selection during bond trading.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/rfq/nse/db/participants` | CRM | Get participants list from local database cache |
| 2 | GET | `/api/crm/rfq/nse/cbrics/participants` | CRM | Get participants from live CBRICS system |
| 3 | GET | `/api/crm/rfq/nse/rfq/participants` | CRM | Get participants from NSE RFQ platform |

## 23. NSE ISIN APIs

Search NSE ISIN codes for bond identification.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/rfq/nse/isin` | CRM | Search and lookup bond ISINs from NSE database |

## 24. Local Data RFQ APIs

Fetch locally cached RFQ reference data.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | GET | `/api/crm/rfq/nse/localdata` | CRM | Get pre-fetched NSE RFQ data for faster CRM access |

## 25. Webhook APIs

Receive NSE notifications for trading events.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | ALL | `/api/webhook/nse/cbrics/notification` | Public (rate limited) | Receive CBRICS event notifications from NSE (deal updates) |
| 2 | ALL | `/api/webhook/nse/rfqs/notification` | Public (rate limited) | Receive RFQ event notifications from NSE (quote updates) |

## 26. Common / File APIs

Contact forms, file uploads, and secure file serving.

| # | Method | Endpoint | Access | Use Case |
|---|--------|----------|--------|----------|
| 1 | POST | `/api/contact/submit` | Public | Submit a contact/enquiry form from the website |
| 2 | POST | `/api/partnership/submit` | Public | Submit a partnership interest form |
| 3 | POST | `/api/strapi/files/upload` | Public | Upload files to Strapi CMS for content management |
| 4 | GET | `/files-public/*path` | Public (token) | Access public files from S3 storage using a token |
| 5 | ALL | `/files/*path` | CRM, USER | Access private files from S3 storage (authenticated) |
| 6 | GET | `/uploads/*path` | CRM, USER | Access uploaded files from local server storage |

---

## Summary

| Category | API Groups | Endpoints | Description |
|----------|------------|-----------|-------------|
| **Auth & Session** | 2, 3 | 19 | Login, signup, OTP, password reset, session management |
| **Bonds & Trading** | 1, 21, 22, 23, 24 | 24 | Bond listings, NSE RFQ trading, ISIN search, participants |
| **CRM Management** | 4, 5, 6, 7, 8, 9, 10, 11, 20 | 39 | Customer, lead, partnership, order, and user management |
| **Customer Journey** | 14, 15, 16, 17, 18, 19 | 45 | KYC onboarding, orders, payments, profile, watchlist, portfolio |
| **Audit & Analytics** | 12, 13 | 28 | Activity tracking, session logs, login monitoring |
| **Webhooks & Files** | 25, 26 | 8 | NSE webhooks, file storage, contact forms |
| **Total** | **26 groups** | **~120** | |
