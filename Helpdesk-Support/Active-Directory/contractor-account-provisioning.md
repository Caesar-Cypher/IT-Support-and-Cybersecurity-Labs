# Active Directory – Contractor Account Provisioning

## 1. Incident Overview
The Procurement department requested an Active Directory account for a contractor joining a six-week warehouse inventory project.

Operations had approved the request. The contract specifically required that the contractor receive access only to resources necessary for the project.

## 2. Requirements
- Create an individual user account for the contractor.
- Restrict access to approved project resources.
- Set an account expiration date corresponding to the six-week contract.
- Configure a temporary password.
- Require a password change at first logon.

## 3. Investigation
Reviewed the account provisioning requirements and confirmed the need for restricted, time-limited access.

## 4. Root Cause
A new contractor required authorised access to company resources to perform assigned warehouse inventory project responsibilities.

## 5. Corrective Action
- Created a new Active Directory user account.
- Configured the account expiration date to reflect the six-week contract.
- Assigned the required project-specific permissions.
- Configured a temporary password.
- Enabled **User must change password at next logon**.

## 6. Verification
Confirmed that the account was successfully created and configured with the required access restrictions and expiration settings.

## 7. Technical Skills Demonstrated
- Active Directory user provisioning.
- Contractor account management.
- Access control and permissions.
- Principle of Least Privilege.
- Account expiration management.
- Secure password configuration.

## 8. Lessons Learned
Contractor accounts should receive only the permissions required to perform their assigned responsibilities.

Time-bound account expiration helps prevent unnecessary access after a contract ends.

The Principle of Least Privilege reduces the risk associated with excessive user permissions.
