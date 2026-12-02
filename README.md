# Active Directory Home Lab

I built this lab to get hands-on with Active Directory, since it shows up in almost every IT help desk posting. It's a Windows Server 2022 domain controller and a Windows 11 client running in VirtualBox. I set up users, groups, Group Policy, and a locked-down file share, then worked through four support tickets on it.

## Lab at a glance

| | |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain | `corp.local` |
| Domain controller | DC01: Windows Server 2022, `192.168.100.10`, runs AD DS and DNS |
| Client | Client01: Windows 11 Enterprise Evaluation, `192.168.100.20`, joined to the domain |
| Network | `LabNet` NAT network, `192.168.100.0/24`, DHCP turned off so I could use static IPs |
| Directory | Corp OU with Computers, Groups, and Users OUs. 11 test users, 4 security groups |
| Policies | Password policy, account lockout, lock screen timeout, mapped HR drive |

```mermaid
flowchart LR
  subgraph LabNet["LabNet 192.168.100.0/24"]
    DC["DC01<br/>Windows Server 2022<br/>192.168.100.10<br/>AD DS + DNS"]
    CL["Client01<br/>Windows 11<br/>192.168.100.20"]
  end
  CL -->|DNS, logon, Group Policy| DC
```

## Tools

Windows Server 2022, Windows 11, Active Directory Domain Services, DNS, Group Policy, VirtualBox, Command Prompt (`ipconfig`, `nslookup`, `whoami`, `gpupdate`, `gpresult`).

---

## What I built

### 1. Network and VMs

I made an isolated NAT network called `LabNet` and turned DHCP off so I could assign static addresses myself.

![VirtualBox VMs](screenshots/01-virtualbox-vms.png)
*DC01 and Client01 running in VirtualBox. Client01 has 2 CPUs, 4 GB RAM, and a 50 GB disk.*

![LabNet NAT network](screenshots/02-nat-network.png)
*LabNet is `192.168.100.0/24` with DHCP disabled.*

### 2. Domain controller

DC01 has a static IP and uses itself for DNS, since it hosts DNS for the domain.

![DC01 ipconfig](screenshots/03-dc01-ip-config.png)
*`ipconfig /all` on DC01: static `192.168.100.10`, primary DNS suffix `corp.local`.*

![Server Manager](screenshots/04-server-manager.png)
*AD DS, DNS, and File and Storage Services installed.*

### 3. OUs, users, and groups

![OU structure](screenshots/05-aduc-ou-structure.png)
*A Corp OU with Computers, Groups, and Users inside it.*

![Users](screenshots/06-aduc-users.png)
*11 test users in Corp > Users.*

![Groups](screenshots/07-aduc-groups.png)
*Four security groups: Helpdesk, HR, IT, and Sales.*

![HR group members](screenshots/08-group-members.png)
*HR group membership when I first set it up.*

### 4. File share and permissions

I shared `C:\Shares\HR`, left the share permissions open to Everyone, and used NTFS permissions to give only the HR group Modify access.

![NTFS permissions](screenshots/09-shared-folder-permissions.png)
*NTFS permissions on the HR folder.*

![Share permissions](screenshots/10-share-permissions.png)
*Share permissions. The stricter of share and NTFS applies, so NTFS does the real work here.*

### 5. Group Policy

![GPO management](screenshots/11-gpo-management.png)
*Four GPOs. Lock Screen Timeout and Map HR Drive are linked to the Corp OU.*

![Password policy](screenshots/12-password-policy.png)
*Password policy: 10 character minimum, complexity on, 24 passwords remembered, 42 day max age.*

![Lockout policy](screenshots/13-lockout-policy.png)
*Lockout policy: 3 invalid attempts, locked for 30 minutes.*

![Drive map GPO](screenshots/14-drive-map-gpo.png)
*A Group Policy Preference that maps `H:` to `\\DC01\HR`.*

### 6. Joining the client and checking it works

![Domain joined](screenshots/15-client-domain-joined.png)
*Client01 shows the full name `Client01.corp.local`, signed in as a domain user.*

![whoami](screenshots/16-client-login-domain-user.png)
*`whoami` returns `corp\jsmith`.*

![ipconfig and nslookup](screenshots/17-client-ip-dns.png)
*Client01 uses `192.168.100.10` for DNS and `nslookup corp.local` resolves. The first "request timed out" line is nslookup trying a reverse lookup of the DNS server's IP. I haven't set up a reverse zone, and the forward lookup still worked.*

![gpupdate and gpresult](screenshots/18-gpresult.png)
*`gpupdate /force` then `gpresult /r`. The Map HR Drive GPO applied and the user is in the HR and IT groups.*

![Mapped drive](screenshots/19-mapped-drive.png)
*The HR drive mapped automatically at sign-in.*

---

## Help desk tickets

These are simulated tickets I worked through in the lab.

### Ticket 1: Password reset

**Problem:** Bonnie Sloth needs her password reset.
**Fix:** In Active Directory Users and Computers, I used Reset Password, set a temporary password, and checked "User must change password at next logon."
**Result:** AD confirmed the password was changed.

![Reset password dialog](screenshots/20a-reset-password-dialog.png)
![Password reset confirmation](screenshots/20b-password-reset-done.png)

### Ticket 2: Locked-out account

**Problem:** Jon Smith can't sign in to Client01 and gets a lockout message.
**Troubleshooting:** That matched my lockout policy (3 bad attempts, 30 minute lock). The Account tab in AD showed the account locked out.
**Fix:** Unlocked the account from the Account tab instead of waiting 30 minutes.
**Result:** Jon signed in successfully.

![Lockout message](screenshots/21a-lockout-message.png)
![Unlock account](screenshots/21b-unlock-account.png)
![Signed in](screenshots/21c-jon-smith-signed-in.png)

### Ticket 3: Access denied to the HR share

**Problem:** Alex Rivera gets "You do not have permission to access \\DC01\HR."
**Troubleshooting:** The share permissions allow Everyone, so the block had to be NTFS. Only the HR group has access to that folder, and Alex wasn't in it.
**Fix:** Added Alex to the HR group.
**Result:** The HR drive opens and shows the files.

![Access denied](screenshots/22a-access-denied.png)
![Add to group](screenshots/22b-add-to-group.png)
![Access granted](screenshots/22c-access-granted.png)

### Ticket 4: Disabled account for a former employee

**Problem:** An employee left and their access needs to be removed.
**Fix:** Disabled the account in AD instead of deleting it.
**Result:** AD confirmed the account was disabled, and a sign-in attempt on Client01 was rejected.

![Account disabled](screenshots/23a-disable-account.png)
![Disabled login fails](screenshots/23b-disabled-login-fail.png)

---

## What I learned

**DNS has to be right before anything else works.** The client only joined and logged in to the domain because I pointed its DNS at DC01. `nslookup corp.local` is now the first thing I'd check on a domain login problem. It also timed out at first on a reverse lookup because I never made a reverse zone. The forward lookup worked fine, but it was good to know why the timeout showed up.

**Double check your own config.** When I reviewed `ipconfig /all` on Client01, the default gateway was set to the domain controller's IP instead of `192.168.100.1`. Domain logins worked anyway, which is why I missed it at first. I fixed it and retook the screenshot.

**Share permissions and NTFS permissions stack.** I left the share open to Everyone and locked the folder down with NTFS permissions for the HR group. The stricter of the two wins, so NTFS controlled access. That made the access denied ticket quick to track down.

**Use groups, not individual users.** Fixing Alex's access took one change: adding him to HR. I never touched the folder permissions.

**Group changes don't show up until the next sign-in.** A user's access token is built at logon, so they need to sign out and back in after being added to a group.

**Disable, don't delete.** Disabling the account blocked sign-in right away, and the account and its group memberships stayed in place in case anyone needed them later.

**Lockouts come from policy.** The lockout message made sense once I looked at my own policy. Unlocking from the Account tab gets the user back in without waiting out the 30 minutes.

**Document as I go.** I built most of this before I started taking screenshots and notes, so I had to go back and capture everything afterward. Next lab I'll keep notes open from the first step.
