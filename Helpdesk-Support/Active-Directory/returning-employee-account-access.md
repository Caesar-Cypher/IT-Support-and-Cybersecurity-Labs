# Active Directory – Returning Employee Account Access

## 1. Incident Overview
A Legal Compliance employee, returning after three months of leave, was unable to access company systems. The reported error was related to her password rather than an incorrect-password notification.

## 2. Reported Symptoms
- The employee could not access company systems.
- The sign-in message indicated a password-related issue.
- The employee had been away from work for three months.
- Access was urgently needed to resume work responsibilities.

## 3. Investigation
Accessed Active Directory Users and Computers (ADUC) and located the employee's user account.

Inspected the account status and discovered that the account was locked out.

## 4. Root Cause
The employee's Active Directory account was locked, preventing successful authentication.

## 5. Corrective Action
- Unlocked the employee's Active Directory account.
- Provided a new temporary password.
- Enabled the **User must change password at next logon** option.
- Ensured the employee would establish a new personal password during the first sign-in.

## 6. Verification
The account was unlocked and configured with a temporary password requiring a change at the next logon.

## 7. Technical Skills Demonstrated
- Active Directory Users and Computers (ADUC).
- User account lockout management.
- Password administration.
- Temporary password configuration.
- First-logon password change enforcement.

## 8. Lessons Learned
An account lockout can prevent a legitimate employee from accessing company resources, even when the employee believes the password is correct.

Help Desk technicians should verify account status in Active Directory before assuming that the user has entered an incorrect password.
