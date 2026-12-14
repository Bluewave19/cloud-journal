# Week 2 – AWS account safety + cost control

## My account snapshot
- Account opened: 03rd December 2026
- Plan: Free plan (ends after 6 months or when credits run out, whichever is first)
- Plan end date: 10 June 2027 (182 days remaining when I checked)
- Credit balance: $(includes $20 earned by setting up a cost budget)
- Decision date: by 10 May 2027, decide whether to upgrade to Paid or let the account close

## Safety checklist
- [x] Root user has MFA
- [x] I don't use root for daily work
- [x] Admin IAM user created (in the admins group) and it has MFA
- [x] Monthly budget with email alerts at 50% and 100% of actual spend, credits excluded
- [x] Billing pages open for the admin user
- [x] $20 credit received for setting up the budget
- [x] Cost Explorer enabled and I can open it (data fills in over the first day or so)

## Why my credits can run out before 6 months
My credits are like a prepaid balance. Every time I use a paid service, AWS takes money out of it. My Free plan ends after 6 months or when the balance hits zero, whichever comes first. So if I use heavy services, or forget to stop something, my credits can run out well before 10 June 2027.
## How I will avoid surprise bills
1. Stop or delete everything I create at the end of each lab session.
2. Use one Region while learning, so nothing hides in another Region.
3. Read budget emails the same day they arrive.
4. Check the Explore AWS widget (credits and days left) once a week.
5. Look up a service's price before I create it.
6. Never put passwords, keys or account IDs on GitHub.
7. Use fahad-admin every day. Root is only for rare account jobs.
8. Don't join AWS Organizations while on the Free plan, it can upgrade me to Paid.

## Screenshot
![Budget alert](images/week.02.budget.png)