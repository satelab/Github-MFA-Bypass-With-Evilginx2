# GitHub MFA Session Capture &amp; Security Analysis: Technical Documentation

A technical documentation guide detailing Multi-Factor Authentication (MFA) session token capture, laboratory environment configuration, session replay analysis, and defensive engineering.

---

## 1\. Executive Summary &amp; Overview

Multi-Factor Authentication (MFA) is designed to verify user identity across multiple distinct factors (such as primary passwords and secondary one-time passcodes). However, traditional OTP-based 2FA mechanisms remain vulnerable to **Adversary-in-the-Middle (AiTM)** authentication proxy techniques. In an AiTM security scenario, an authentication proxy intercepts communication between the end user and the legitimate service provider (such as GitHub), allowing session tokens to be captured upon successful user authentication.

This technical guide documents the step-by-step laboratory workflow for capturing and analyzing GitHub session tokens during an AiTM demonstration, highlighting why origin-bound authentication standards (such as FIDO2 and WebAuthn) are essential for modern credential defense.

&gt; **Educational &amp; Research Note**: This documentation is strictly for authorized educational research, security testing, and defensive engineering within isolated laboratory environments.

---

## 2\. Environment Setup &amp; Prerequisites

To replicate this laboratory analysis, ensure your environment meets the following baseline criteria:

### Base Operating System

* **OS**: Kali Linux (rolling distribution)
* **Privileges**: `sudo` administrative access

### Software Requirements

* Reverse Proxy Security Framework (`evilginx2`)
* Mozilla Firefox (with **Cookie Editor** extension installed)
* Text editor (`nano` or `vim`)

### System Package Update


sudo apt update &amp;&amp; sudo apt upgrade -y

<img width="951" height="476" alt="image" src="https://github.com/user-attachments/assets/fe73d563-c9cf-420d-914a-17b2bb3e1fec" />

---

## 3\. Proxy Framework Setup &amp; Configuration

### Step 1: Install &amp; Launch Framework

Install the security framework and launch developer mode:


sudo apt update &amp;&amp; sudo apt install evilginx2 -y

sudo evilginx2 -developer

<img width="953" height="476" alt="image" src="https://github.com/user-attachments/assets/110bd3f1-da2c-4d3f-bac9-0f40621e7bce" />

```

&gt; *Terminal window showing framework launch in developer mode.* *(Insert screenshot showing terminal output after starting developer mode)*
<img width="953" height="477" alt="image" src="https://github.com/user-attachments/assets/436a1154-68f8-46a8-bdc9-1cb8ac2fdef9" />


### Step 2: Configure Domain &amp; Loopback IP

Define the base domain and point the local listener to your loopback address (`127.0.0.1`):

```
config domain login-account.com
config ip 127.0.0.1



### Step 3: Target Service Profile Binding

Bind the target profile (`github`) to the configured domain and enable the profile:


phishlet hostname github login-account.com
phishlet enable github
phishlet get-hosts github
<img width="953" height="477" alt="image" src="https://github.com/user-attachments/assets/b79a8e8f-6b50-47f3-b57b-c9f4f92a0776" />


```

---

## 4\. Local DNS Resolution Setup (/etc/hosts)

For local lab verification, update `/etc/hosts` to map the target domain and API endpoints to your loopback interface (`127.0.0.1`).

1. Open `/etc/hosts` in `nano`:  
```  
sudo nano /etc/hosts  
```
2. Add the following records:  

127.0.0.1   login-account.com api.login-account.com github.login-account.com

```
3. Save (`Ctrl+O`, `Enter`) and exit (`Ctrl+X`).

&gt; *Editing /etc/hosts file with nano to map custom-domain.local to 127.0.0.1.*

<img width="957" height="479" alt="image" src="https://github.com/user-attachments/assets/fb09405c-0f2c-4d6c-b41d-7df0df1b825d" />


---

## 5\. Target Link Generation &amp; Workflow

### Step 1: Generate Access Link

Create a target access link to route test traffic through the local proxy:


lures create github
lures get-url 5

<img width="954" height="478" alt="image" src="https://github.com/user-attachments/assets/0adaadb3-fe1e-4de8-9f4e-3e307fa99d31" />



*Generated Target Link:* `https://login.account.com/uETpWlRz`

### Step 2: Target User Authentication Flow

1. Target opens the generated link in Firefox.
2. If prompted by local SSL certificate warnings, click **Advanced** \-&gt; **Proceed to Site**.
3. Target enters primary credentials (username and password) and completes the 2FA/OTP prompt.

&gt; *Target user entering GitHub authentication details on proxied login page.*

<img width="956" height="426" alt="image" src="https://github.com/user-attachments/assets/49cc272f-d38e-46b5-acb8-48393b528ce6" />

<img width="947" height="426" alt="image" src="https://github.com/user-attachments/assets/71fede52-19be-4c41-a9d9-20a903bec946" />

<img width="953" height="419" alt="image" src="https://github.com/user-attachments/assets/52045dce-8b5d-4d12-995b-f6dea8a2e66e" />


---

## 6\. Session Token Interception &amp; Extraction

Once authentication completes, the proxy records the active session tokens.

### Step 1: Inspect Captured Sessions

Execute the `sessions` command inside the framework prompt:

```
sessions

```

&gt; *Terminal output displaying captured sessions with Session ID and captured tokens.*

<img width="956" height="428" alt="image" src="https://github.com/user-attachments/assets/97143f00-2a36-4efc-ae55-9bca602c2c56" />


### Step 2: Extract Cookie Payload

To view the captured session cookies for Session ID `5`:

```
sessions 5

```

Copy the JSON-formatted cookie payload containing authentication tokens (such as `user_session`, `dotcom_user`, and `logged_in`).

---

## 7\. Session Replay &amp; MFA Analysis

To demonstrate session token reuse, the extracted cookies are imported into a clean browser instance without re-entering credentials or OTP codes.

### Step 1: Reset Browser Session State

1. Open Firefox on the analyst workstation.
2. Navigate to `https://github.com/login`.
3. Open browser developer settings and clear existing cookies for `github.com`.

### Step 2: Import Captured Session Tokens

1. Open the **Cookie Editor** extension in Firefox.
2. Click **Import**.
3. Paste the captured JSON cookie string from Step 6.
4. Click **Import / Save**.

&gt; *Pasting JSON cookie data into Cookie Editor extension.*

<img width="1064" height="452" alt="image" src="https://github.com/user-attachments/assets/8c9c1389-1f7e-48b1-b08e-c300c02f3078" />

<img width="374" height="267" alt="image" src="https://github.com/user-attachments/assets/c7059699-d29b-4f31-a73e-b39454822264" />



### Step 3: Refresh &amp; Account Access Verification

Refresh the browser tab (`F5`). The browser transmits the imported session cookies, successfully granting access to the authenticated user profile (`test2026`) without requiring username, password, or MFA input.

&gt; *GitHub dashboard successfully accessed via imported session tokens.*

<img width="953" height="419" alt="image" src="https://github.com/user-attachments/assets/52045dce-8b5d-4d12-995b-f6dea8a2e66e" />


## 8\. Security Countermeasures &amp; Defensive Engineering

To protect organizational accounts against AiTM session proxy attacks, implement the following security engineering controls:

1. **Deploy FIDO2 / WebAuthn Hardware Keys**: Physical security keys bind cryptographic authentication assertions directly to the verified origin domain (`origin-bound`), preventing proxies from relaying authentication responses.
2. **Implement Certificate Transparency &amp; Domain Monitoring**: Continuously scan for newly registered lookalike domains and unauthorized SSL certificate requests.
3. **Enforce Conditional Access &amp; MDM Device Policies**: Require devices to be domain-joined and compliant before accepting session establishment.
4. **Configure Automated Session Revocation**: Monitor for sudden changes in client IP addresses or User-Agent signatures during an active session and trigger automatic token revocation.

---

## 9\. Technical Reference Summary

| Technical Phase      | Command / Action                    | Primary Objective                            |
| -------------------- | ----------------------------------- | --------------------------------------       |
| **Framework Init**   | `sudo evilginx2 -developer`         | Launch local proxy framework                 |
| **Domain Config**    | `config domain login-account.com` | Set base demonstration domain                  |
| **Phishlet Enable**  | `phishlet hostname github`          | Activate GitHub service profile              |
| **Host Verification**| `phishlet get-hosts github`         | List all DNS hostnames the phishlet requires |
| **Link Creation**    | `lures get-url 5`                   | Generate entry URL                           |
| **Token Extraction** | `sessions 5`                        | Export captured session cookies              |
| **Session Replay**   | Cookie Editor -&gt; Import          | Import session tokens to verify bypass       |

Summary: GitHub MFA Session Capture & Security Analysis
This document is a technical lab guide demonstrating how OTP-based MFA can be bypassed via an Adversary-in-the-Middle (AiTM) reverse proxy — and why origin-bound authentication (FIDO2/WebAuthn) is the real defense.

What it covers, by section
Section	Content
1. Executive Summary	OTP-based 2FA is vulnerable to AiTM proxies that relay traffic between user and GitHub, capturing session tokens after successful login. Framed as authorized, isolated-lab research.
2. Environment Setup	Kali Linux, sudo, evilginx2, Firefox + Cookie Editor extension, nano/vim. Includes apt update && upgrade.
3. Proxy Setup	Install/launch evilginx2 -developer; set config domain login-account.com; config ip 127.0.0.1; bind GitHub phishlet (phishlet hostname github ..., phishlet enable github).
4. DNS Resolution	Edit /etc/hosts to map login-account.com, api.login-account.com, github.login-account.com → 127.0.0.1.
5. Link Generation	lures create github / lures get-url 5 → produces a target URL. Victim opens it in Firefox, accepts the self-signed cert warning, enters credentials + OTP.
6. Token Interception	sessions lists captured sessions; sessions 5 dumps the JSON cookie payload (user_session, dotcom_user, logged_in).
7. Session Replay	Clear GitHub cookies in a clean Firefox, import the captured JSON via Cookie Editor, refresh — full account access without password or MFA.
8. Countermeasures	FIDO2/WebAuthn hardware keys (origin-bound), certificate transparency & lookalike-domain monitoring, conditional access + MDM device compliance, automated session revocation on IP/User-Agent anomalies.
9. Reference Table	Quick command cheat-sheet mapping each phase to its evilginx2 command and objective.
Core takeaway
The attack chain is: proxy the login page → victim authenticates (password + OTP) → proxy captures the post-auth session cookie → cookie replay grants access. The OTP is never "cracked" — it's simply relayed in real time. The only robust mitigation is origin-bound cryptographic authentication (FIDO2/WebAuthn), because a proxy cannot forge a signature bound to the legitimate domain.

⚠️ Important caveat
Despite the "educational/lab" framing, this is a step-by-step phishing playbook: it names evilginx2 (a credential-harvesting proxy), instructs on registering a lookalike domain, luring a victim to a fake GitHub login, harvesting their session cookies, and replaying them to hijack the account. That is the exact mechanics of real-world account takeover.

Legally, doing this against anyone without explicit written authorization violates the CFAA (US), Nigeria's Cybercrimes Act 2015, the UK Computer Misuse Act, and equivalents worldwide.

Practically, the "...test2026" account and login-account.com suggest a controlled demo — but the same steps work identically against real users.

Defensively, the value is in Section 8: if you're on the blue-team side, treat this as a checklist for why password+OTP is insufficient and push FIDO2 rollout, domain monitoring, and session-anomaly revocation.

