# UniShoping Admin

Admin portal for the UniShoping marketplace.

## Live app
https://dvc36360-bot.github.io/UniShoping-admin/

## First administrator setup
The portal uses the existing Supabase Auth account. A user must be explicitly authorised in the database before the admin dashboard opens.

1. Create/sign in to the intended administrator account using the Buyer or Seller app.
2. In the Supabase SQL Editor for the **Marketplace store** project, run the following after replacing the email with that account's exact email:

```sql
insert into public.platform_admins (user_id)
select id
from auth.users
where lower(email) = lower('YOUR-ADMIN-EMAIL@example.com')
on conflict (user_id) do nothing;
```

3. Sign in at the Admin app with that same account.

Do not add an email address unless you control that account. Never put a Supabase service-role/secret key in this repository. The admin portal uses only the public publishable key; privileged reads and actions are checked by database functions against `platform_admins`.

## Current modules
- Overview statistics
- Business directory and activate/suspend control
- Buyer/seller account directory
- Orders and payment status view
- Business report review queue
- Registration history
- Buyer/seller terms acceptance audit
- Platform commission setting
- Email blacklist (also blocks new Supabase Auth sign-ups for listed addresses)

## Important
Live checkout and payment settlement are not connected. The app must not mark orders paid or decrement stock until a server-verified payment callback has been implemented and tested. PayFast credentials belong in server-side secrets, never in browser code.
