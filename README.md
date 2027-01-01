# Maxway Auto Care LLC — Workshop Management System

Modern responsive workshop management system for Maxway Auto Care LLC, UAE. English interface; AED currency. Brand colours: red `#FD0015`, charcoal `#3A3A3E`, on a white interface.

## Included
- Mobile-friendly dashboard
- New job card creation
- Customer and vehicle records
- Job status tracking
- Employees, expenses, spare parts and bank account

## Preview
Open `index.html` (staff dashboard) or `customer.html` (customer area) in a modern browser.

## Free deployment
You can publish this static prototype using Cloudflare Pages (free plan): https://dash.cloudflare.com/
Create a Pages project and upload the ZIP (or extracted folder containing `index.html`). You will receive a `*.pages.dev` address.

## Important
This is a frontend prototype, not a production ERP. Data is stored in the current browser using localStorage and does not sync across devices or staff. It has no secure authentication, shared database, cloud backup, VAT-compliant invoice engine or protected role permissions. Do not enter real customer/payment information yet. A production release needs a secure backend/database, authentication, role permissions, backups, audit logs and validated UAE VAT invoice rules. Free hosting/database plans have usage limits and may change.

## Confirm before public launch
Add the verified business phone/WhatsApp, exact address/map pin, email, opening hours, approved logo (`maxway-logo.png` is included), real workshop photos and applicable VAT/trade-licence details.


## Spare parts purchases & commission

1. Run `supabase_spare_parts.sql` once in the Supabase SQL Editor (creates the `job_parts` table, staff-only access).
2. Staff app → **Job Cards → 🔧 Parts** to record parts bought for a vehicle, or open **Spare Parts Purchases** in the menu for totals, a by-vehicle summary, all records and CSV export.
3. Parts marked **Required** get a commission (default **30%**) added on top of the purchase cost:
   `customer price = quantity × unit cost × (1 + commission %)`. The rate is saved on each record, so changing the default later never alters past purchases. Customers never see purchase cost or commission.
