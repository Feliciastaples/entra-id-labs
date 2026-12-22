# Microsoft Entra ID Labs

## Goal
Rebuild the identity setup from my Okta labs in Microsoft Entra ID.
The first lab bulk-creates nine fictional users (Hey Arnold
characters) for a fictional company, P.S. 118 Digital, and organizes
them into department groups. Later labs cover SAML SSO to Salesforce,
dynamic groups, Conditional Access, and delegated administration, so
each one can be compared with the Okta version.

My Okta labs are here:
[okta-bulk-import](https://github.com/Feliciastaples/okta-bulk-import)

## Lab 1: Bulk User Creation and Department Groups

### Starting point: Entra ID Free
The tenant had no licenses assigned, so it was running on Entra ID
Free. The Licensed features page lists what that tier includes.

![No licenses](screenshots/00-licenses-none.png)
![Licensed features, Free tier](screenshots/00a-licensed-features-free.png)

### Before the import
The tenant had one user, my admin account.

![Users before](screenshots/01-users-before.png)

### Bulk create from CSV
Entra provides a CSV template under Users > Bulk operations > Bulk
create. It has 17 columns, and the first three are required: Name
(`displayName`), User name (`userPrincipalName`), and Initial password
(`passwordProfile`). I filled in one row per user and kept the
template's header row exactly as downloaded.

| Department | Users |
|---|---|
| IT | Arnold Shortman |
| Support | Gerald Johanssen, Eugene Horowitz |
| Security | Phoebe Heyerdahl, Helga Pataki, Stinky Peterson |
| Sales | Rhonda Lloyd, Harold Berman, Sid |

The file I published is [entra-users-public.csv](entra-users-public.csv).
It uses a placeholder domain and `REDACTED` in the password column.
The file I actually uploaded used my real tenant domain and a test
password, and is excluded from the repo.

Choices in the CSV:
- Usernames follow `firstname.lastname@<tenant domain>`, matching the
  Okta labs.
- Account enabled is `true`.
- Usage location is `US` for everyone. Entra requires one before it
  will assign a license, and the value doesn't matter for these
  fictional users.
- Sid has no last name, because the Okta lab only listed "Sid".

![Bulk create panel](screenshots/02-bulk-create-panel.png)
![Upload validated](screenshots/03-bulk-create-upload.png)
![Bulk operation results](screenshots/04-bulk-operation-results.png)

### Results
All nine users were created, and the user list went from 1 to 10.

![Users after](screenshots/05-users-after-import.png)

The Department attribute mapped from the CSV:

![Rhonda's department](screenshots/06-user-profile-department.png)

### Groups
Created four security groups to match the departments: IT, Support,
Security, and Sales. Each uses Assigned membership, so members are
added by hand. Dynamic membership, the Entra version of Okta group
rules, comes in a later lab.

![Groups before](screenshots/07-groups-before.png)
![Group create form](screenshots/08-group-create-form.png)
![Groups created](screenshots/09-groups-created.png)

Membership of each group:

![Support members](screenshots/10-group-support-members.png)
![IT members](screenshots/11-group-it-members.png)
![Security members](screenshots/12-group-security-members.png)
![Sales members](screenshots/13-group-sales-members.png)

### Problem: member search returned nothing
After creating the groups, I searched for users in the group's Members
page and nothing came back. That search box only filters people who
are already in the group, so it was empty. Members have to be added
with **+ Add members**, which opens a separate picker that searches
the whole directory. After using that, each user showed up and I could
select them.

## Okta vs. Entra, so far

| Task | Okta | Entra ID |
|---|---|---|
| Bulk create | CSV import with firstName, lastName, email, login | CSV template with displayName, userPrincipalName, and a password |
| Account state after import | Staged until activated | Created as enabled accounts |
| Login name | Could be any email, including example.com | Has to use a domain verified in the tenant |
| Groups | Assigned by hand, then automated with group rules | Assigned by hand, with dynamic groups planned |
| Department attribute | Mapped from the CSV | Mapped from the CSV |

Assigned groups work the same in both platforms: changing a user's
department doesn't move them between groups.

## What I Learned
- The Entra bulk create template has 17 columns and only three are
  required.
- Usernames have to use a domain that belongs to the tenant, so the
  `example.com` addresses from the Okta labs couldn't be reused.
- Users are created enabled right away, unlike the staged users from
  the Okta CSV import.
- A group with Assigned membership doesn't react to the Department
  attribute.
- A separate public CSV with a placeholder domain and a redacted
  password lets the data be published without exposing the tenant.

## Next
- SAML SSO to Salesforce with group assignment
- Dynamic groups and a department mover test
- Conditional Access requiring MFA for Sales
- Delegated administration with an administrative unit