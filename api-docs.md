# MeraDhan - API List with Use Cases

## API Groups Overview

| # | API Group | Total Endpoints | Use Case |
|---|-----------|-----------------|----------|
| 1 | Bonds | 9 | Manage bond listings - search, filter, view ongoing/upcoming deals. CRM admins can create and update bond data. Public users can browse and search bonds by ISIN. |
| 2 | CRM Auth | 4 | CRM staff login/logout using OTP-based authentication. Verify OTP, manage sessions for admin panel access. |
| 3 | Customer Auth | 15 | End-user registration and login flow - signup with email/mobile OTP verification, sign-in with password or OTP, forgot/reset password, email verification, and logout. |
| 4 | CRM Customers | 6 | CRM staff manage customer records - list/filter customers, view full profile, create new customers, update details. Super admins can soft-delete or permanently delete customers. |
| 5 | CRM Dashboard | 2 | Dashboard analytics for CRM panel - shows summary metrics (total customers, leads, orders) and sales performance charts with date comparisons. |
| 6 | CRM Leads | 6 | Lead management for sales team - create, view, update, delete leads. Filter/search leads list and view lead source summary analytics. |
| 7 | Leads Follow-Up | 4 | Track follow-up notes on leads - CRM staff can add, view, edit, and delete follow-up entries for each lead to track sales conversations. |
| 8 | CRM Partnership | 5 | Manage partnership/channel partner records - CRUD operations for partnership enquiries with filtering support. |
| 9 | Partnership Follow-Up | 4 | Track follow-up notes on partnerships - similar to lead follow-ups, allows CRM staff to log interactions with partners. |
| 10 | CRM Orders | 3 | CRM staff view and manage customer orders - list all orders, view order details by ID, and update order status (approve/reject/process). |
| 11 | CRM Users | 6 | Manage CRM staff accounts - create new CRM users, view user profiles, update roles/permissions. Super admins can delete users. View user summary. |
| 12 | CRM Audit Logs | 14 | Track CRM staff activity - page view tracking (start/end/update), login logs, activity logs, session logs. Group tracking by authenticated/unknown users. Used for security monitoring and compliance. |
| 13 | Meradhan Audit Logs | 14 | Track customer website activity - page tracking for the public MeraDhan site, login/activity/session logs for customers. Web tracking for analytics and user behavior analysis. |
| 14 | Customer KYC | 21 | Full KYC onboarding flow - PAN verification, Aadhaar verification, selfie capture, signature upload, bank account verification (IFSC lookup), demat account submission, e-sign document signing, KYC data storage per step, KYC level check, and PDF download. CRM admins can view customer KYC/KRA data. |
| 15 | Customer Order | 7 | End-user bond purchase flow - preview order with pricing, make payment, cancel order, check order status, view order history, download order PDF, and log order events. |
| 16 | Customer Payment | 1 | Payment gateway webhook - receives payment confirmation/failure callbacks from the payment provider (e.g., Razorpay) to update order payment status. |
| 17 | Customer Profile | 11 | Customer account management - update mobile number (with OTP verification), toggle WhatsApp preference, add/remove/set primary bank accounts, add/remove/set primary demat accounts, save risk profile questionnaire answers. |
| 18 | Customer Watchlist | 4 | Personalized watchlist - customers can add/remove bonds and issuer notes to their watchlist for quick access and tracking. |
| 19 | Customer Bonds | 1 | View purchased bonds - customers can see their bond holdings/portfolio. |
| 20 | Trash | 3 | Recycle bin for deleted customers - view soft-deleted customers, restore them, or permanently delete (super admin only). |
| 21 | RFQ (NSE) | 10 | NSE Request for Quote trading - find/view RFQs, add ISINs to RFQ, negotiate (accept/terminate), propose deals, accept/reject deals, view deal amendments, and view settled orders. Core bond trading workflow via NSE. |
| 22 | CBRICS Participants | 3 | Fetch trading participants - get participant lists from local DB, CBRICS system, and RFQ platform for counterparty selection during bond trading. |
| 23 | NSE ISIN | 1 | Search NSE ISIN codes - lookup bond ISINs from NSE database for RFQ deal creation. |
| 24 | Local Data RFQ | 1 | Fetch locally cached RFQ reference data - serves pre-fetched NSE RFQ data for faster CRM access. |
| 25 | Webhooks | 2 | Receive NSE notifications - webhook endpoints that NSE calls to notify about CBRICS and RFQ events (deal updates, status changes). |
| 26 | Common / Files | 6 | Contact form submission, partnership enquiry form, Strapi CMS file upload, and secure file serving from S3 storage and local uploads directory. |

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
