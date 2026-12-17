# Supabase setup

Each real study needs a new Supabase project used only as that study's [Study Backend](../data/study-backend.md).

## Before activation

1. Create a new Supabase project in the research team's organization.
2. Enable anonymous sign-ins for that project.
3. In the dashboard wizard, configure the study features first.
4. Open the Data Backend step and download both generated files: **1. database structure** and **2. security**.
5. Review them, then run file 1 and then file 2 in the new project's SQL Editor.
6. Generate one backend UUID and use the same value in `study_backend_metadata.backend_instance_id` and the dashboard's Backend ID.
7. Enter the project's public URL and anon/publishable key in the dashboard. Never enter the service-role/secret key. The URL should have the format https://project-id.supabase.co and can be found in the dialog box that opens when you click Connect. The URL and publishable key are both in the .env.local file shown in step 2 of the Framework tab.
8. Ensure the metadata's stable study ID, expected code, schema version, and active state match the study.
9. Use **Test connection** on the Study Backend step to confirm the project matches the study.
10. Run verification with disposable test participants before production use.

## The study_backend_metadata table

File 1 creates this one-row table, which tells the app which study this backend belongs to. Steps 6 and 8 above are about its values. When a participant enrolls, the app checks them against the study's settings in the dashboard, and refuses to send data if they don't match.

--8<-- "generated/tables/study_backend_metadata.md"

To check the values after running both files, run this in the SQL Editor and compare the result with the study in the dashboard:

--8<-- "generated/queries/check-backend-identity.md"

??? note "SQL definition"

    --8<-- "generated/sql/study_backend_metadata.md"

## What the setup files contain

The generated files are tailored to the study's enabled HealthKit identifiers and media setting:

- **File 1, database structure:** the tables, functions, Storage bucket, and identity row the Inoxity app needs to store and sync the study's data.
- **File 2, security:** row level security, policies, and which functions signed-in participants may call, followed by optional hardening suggestions. Run it after file 1. Don't skip it: without it, Supabase's defaults leave the tables readable by anyone with the project's anon key, which ships inside the app.

!!! warning "Important note on security"
    The Inoxity team does not provide or take responsibility for the security of your study's database. Security rules must be developed based on study-specific and institutional policies, so that they align with your study's requirements, including data sensitivity, regulatory compliance (e.g., IRB, HIPAA), and ethical guidelines. The security file is a starting template only: it contains the access rules the Inoxity app needs to work with your database, and your team should review and adapt it. For an overview of how these rules work, see [Security architecture](../data/security.md) and Supabase's [Row Level Security guide](https://supabase.com/docs/guides/database/postgres/row-level-security).

## Schema-version check

The dashboard currently creates schema version {{ schema_version }} configurations, and the app accepts versions 2 through {{ schema_version }}. A new backend should declare support for the actual active configuration version. The metadata does not update automatically when the dashboard schema version changes.

## Testing

Test the production-configured app on a physical iPhone. Confirm:

- the code routes to the intended study;
- backend identity verification succeeds;
- enrollment and enabled feature data reach only this Study Backend;
- another anonymous user cannot access the first user's data;
- expected retries are idempotent;

## Updating an existing backend

Do not paste newly generated setup files over an existing project without review. Table-creation statements are not universally idempotent. Compare the scripts and apply only required additions or changes, with a backup and database review appropriate to the study.
