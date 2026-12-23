# Microsoft Entra ID Labs

## Goal
Rebuild the identity setup from my Okta labs in Microsoft Entra ID.
The first lab bulk-creates nine fictional users (Hey Arnold
characters) for a fictional company, P.S. 118 Digital, and organizes
them into department groups. The second connects Entra ID to
Salesforce with SAML single sign-on. Later labs cover dynamic groups,
Conditional Access, and delegated administration, so each one can be
compared with the Okta version.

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

## Lab 2: SAML SSO to Salesforce
Connected Entra ID to the same Salesforce Developer Edition org I used
in the Okta labs, so a user can sign in to Salesforce through Entra.
This is the Entra version of Okta Part 3.

### Before changing anything
Salesforce's My Domain login page already used an Okta SAML setting
from the earlier labs, and that Okta org has since expired. Before
adding a new login method I checked that the Login Form option was
still enabled, so a SAML mistake couldn't lock me out of the org.

![Salesforce authentication config, before](screenshots/14-salesforce-auth-config-before.png)

### Entra side
Added the Salesforce app from the gallery under Enterprise
applications and set up SAML single sign-on. The Basic SAML
Configuration uses my Salesforce My Domain URL in all three fields,
with `https://` and no trailing slash.

| Entra field | Value |
|---|---|
| Identifier (Entity ID) | `https://<my-domain>.my.salesforce.com` |
| Reply URL (ACS) | `https://<my-domain>.my.salesforce.com` |
| Sign on URL | `https://<my-domain>.my.salesforce.com` |

I used a placeholder for the domain, because the real value is my
org's address.

![Entra Salesforce app created](screenshots/15-entra-salesforce-app-created.png)
![Basic SAML configuration](screenshots/16-entra-saml-basic-config.png)

Then downloaded the Federation Metadata XML from the SAML
Certificates section. The file contains the tenant ID, so it is not
in this repo.

![SAML certificates](screenshots/17-entra-saml-certificates.png)

### Salesforce side
In Setup > Single Sign-On Settings, I turned on SAML, chose New from
Metadata File, and uploaded the Entra XML. The new setting is named
EntraID. Salesforce reads the identity from the Federation ID field,
in the NameIdentifier element of the Subject statement. The Entity ID
has to match the Identifier I entered in Entra exactly.

![Salesforce SAML setting](screenshots/18-salesforce-saml-setting.png)

Then added EntraID as an authentication service on the My Domain login
page, and kept Login Form checked.

![Authentication config, after](screenshots/19-salesforce-auth-config-after.png)

### Matching the user
Entra sends the user's `userPrincipalName` as the Name ID, in Email
address format.

![Name ID claim](screenshots/21-entra-name-id-claim.png)

Salesforce finds the user by comparing that value with the Federation
ID on the user record, and the match is case-sensitive. I set Rhonda
Lloyd's Federation ID to her Entra username.

![Rhonda's Federation ID](screenshots/20-salesforce-rhonda-federation-id.png)

### Finding: group assignment is blocked on the free tier
In the Okta labs I gave Salesforce access to the Sales group. In Entra
I tried the same, and the Add Assignment page showed a banner saying
groups are not available for assignment because of the tenant's plan
level.

![Group assignment blocked](screenshots/22a-entra-group-assignment-blocked.png)

So I assigned Rhonda individually, with the Standard User role. This is
the kind of assignment that caused the leftover access in Okta Part 4,
where a direct assignment survived a department change. It was the only
option on the free tier. Once the licensed features are available, I
plan to switch the app to the Sales group.

![Rhonda assigned](screenshots/22b-entra-rhonda-assigned.png)

### Test
Signed in as Rhonda in a private window at the My Apps portal. The
Salesforce tile appeared on her dashboard, and opening it loaded
Salesforce as Rhonda, with no separate Salesforce password.

![Rhonda's My Apps dashboard with the Salesforce tile](screenshots/23-salesforce-sso-success.png)
![Salesforce Seller Home signed in as Rhonda](screenshots/23a-salesforce-sso-success.png)
### Cleanup
After the test I removed the old Okta service from the My Domain login
page and left Login Form and EntraID enabled.

![Authentication config, final](screenshots/26-salesforce-auth-config-final.png)

## Okta vs. Entra

| Task | Okta | Entra ID |
|---|---|---|
| Bulk create | CSV import with firstName, lastName, email, login | CSV template with displayName, userPrincipalName, and a password |
| Account state after import | Staged until activated | Created as enabled accounts |
| Login name | Could be any email, including example.com | Has to use a domain verified in the tenant |
| Groups | Assigned by hand, then automated with group rules | Assigned by hand, with dynamic groups planned |
| Department attribute | Mapped from the CSV | Mapped from the CSV |
| SAML metadata | Metadata from the Okta app | Federation Metadata XML downloaded from the Entra app |
| Identity match in Salesforce | Okta username had to match the Salesforce username | Federation ID had to match the Name ID, which is the userPrincipalName |
| Giving a group app access | Worked on the trial | Blocked on the free tier |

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
- The group's member search only filters current members. Adding
  people uses a separate picker.
- For Salesforce SAML, the Entity ID in Salesforce has to match the
  Identifier in Entra exactly.
- Salesforce matches the SAML Name ID to the Federation ID field, and
  the match is case-sensitive.
- Group assignment to an enterprise app is not available on the free
  tier, so access had to be given to individual users.
- Keeping the Login Form option on while testing SAML protects against
  locking yourself out.
- The login can be checked in two places: Salesforce Login History and
  the Entra sign-in log.
- Metadata XML files contain tenant details and should not be
  committed.

## Next
- Dynamic groups and a department mover test
- Switch the Salesforce app to the Sales group assignment
- Conditional Access requiring MFA for Sales
- Delegated administration with an administrative unit