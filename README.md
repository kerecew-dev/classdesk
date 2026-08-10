# ClassDesk Real V2

This package is connected to the real ClassDesk Supabase project.

## What is wired to live data now
- public homepage
- Teacher Only signup/signin/payment handoff
- institution setup requests
- ClassDesk Owner dashboard
- provision institution from request
- create institution manually
- suspend/activate institutions
- workspace selector
- Principal/Admin multi-role staff invitation and access management
- Academic Year / Term / Class / Subject creation
- Student creation and student list
- Student profile reading (details, guardians, notes, communications, reports)
- live dashboard counts
- student and staff birthday reminders
- Records Vault list
- support request storage
- Stripe Customer Portal invocation
- role-aware navigation and database-backed permissions

## Backend already live for later UI modules
- flexible grading / activities / evidence / rubrics
- Unit → Term → Year result snapshots
- student attendance + detailed notes
- staff attendance
- teaching records and protected resource storage
- behaviour stars/demerits
- issue logs and interventions
- grade submission / locking / change requests
- calendar / timetable / cover teaching
- report templates / generated reports / daily closeouts
- family report schedules / parent communication records
- student promotion / transfer / withdrawal / graduation
- notifications
- saved chart configurations
- archive log and audit log

## Still required before public launch
1. Host the frontend on a real domain.
2. Configure Supabase Auth Site URL and redirect URLs to that domain.
3. Configure Stripe live secrets and Stripe Price IDs as Supabase Edge Function secrets.
4. Configure the Stripe webhook URL and required events.
5. Connect an email provider for actual parent/support outgoing email (database records already exist).
6. Replace draft Privacy Policy and Terms with legally reviewed versions.
7. Complete UI wiring for gradebook, attendance, resources, report builder/analytics and archive restore actions.

## Security
Never put Stripe secret keys or Supabase secret/service keys in browser files.
The browser contains only the Supabase publishable key, and Row Level Security controls access.

## ClassDesk Owner bootstrap
The owner email is recognised as `kerecew@gmail.com`. It can create a normal Auth account through the public sign-up form without being sent to Teacher payment checkout. After confirmation/sign-in, the ClassDesk Owner workspace appears even with no Teacher subscription.
