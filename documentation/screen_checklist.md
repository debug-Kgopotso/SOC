# SOC screen checklist

Every security event in this app is simulated. The app does not scan, contact, or monitor a real network.

Phase 5 is finished when every row below works.

## Roles

| Role | Can do |
| --- | --- |
| Public | Use Home, Register, and Login. No account yet. |
| Viewer | Default for every new account. Read the dashboard, events, and threats. |
| Analyst | Everything a Viewer can do, plus block and unblock threats, run the simulator, and read the audit log. An admin grants this role. |
| Admin | Everything an Analyst can do, plus list users, change roles, and unlock accounts. The first admin is created from environment variables when the app starts. |

## Screens and actions

| Screen | Action | Who |
| --- | --- | --- |
| Home | Open the home page | Public |
| Home | Go to Register | Public |
| Home | Go to Login | Public |
| Home | Go to the dashboard | Viewer, Analyst, Admin |
| Register | Create an account with full name, username, email, and password | Public |
| Register | See a validation error when the input is invalid | Public |
| Register | New account receives the Viewer role | Public |
| Register | Read that this is a demo and a real password must not be reused | Public |
| Register | Read that email and IP address are stored, and how to ask for deletion | Public |
| Login | Sign in with username and password | Public |
| Login | Stay signed in after the page is refreshed | Viewer, Analyst, Admin |
| Login | See the same error for a wrong username and a wrong password | Public |
| Login | Account locks after 5 failed sign-ins and cannot sign in | Public |
| Login | Further sign-in attempts are rate-limited | Public |
| Any protected screen | Signed-out visitor is sent to Login | Public |
| Any protected screen | Sign out | Viewer, Analyst, Admin |
| Any protected screen | See a loading state while data is loading | Viewer, Analyst, Admin |
| Any protected screen | See an empty state when there is no data | Viewer, Analyst, Admin |
| Any protected screen | See an error state when the request fails | Viewer, Analyst, Admin |
| Any protected screen | See access denied when the role is too low | Viewer, Analyst, Admin |
| Dashboard | See event counts by severity | Viewer, Analyst, Admin |
| Dashboard | See how many logins failed in the last hour | Viewer, Analyst, Admin |
| Dashboard | See active events | Viewer, Analyst, Admin |
| Dashboard | Filter and page through events | Viewer, Analyst, Admin |
| Threats | See the threat list | Viewer, Analyst, Admin |
| Threats | Block a threat | Analyst, Admin |
| Threats | Unblock a threat | Analyst, Admin |
| Simulator | See a visible "Simulated data" label | Analyst, Admin |
| Simulator | Run the simulator and create practice rows for every event type | Analyst, Admin |
| Simulator | Every created row is marked simulated | Analyst, Admin |
| Audit log | Read the audit log | Analyst, Admin |
| Audit log | Log shows register, login, logout, and failed login | Analyst, Admin |
| Users | See the user list | Admin |
| Users | Change a user's role | Admin |
| Users | Unlock a locked account | Admin |
