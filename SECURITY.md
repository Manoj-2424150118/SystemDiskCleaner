# Security Policy

## Supported Versions

Security fixes are applied to the current development branch only. Older
snapshots and forks are not maintained.

| Version | Supported |
| --- | --- |
| `main` branch | Yes |
| Older snapshots | No |
| Forks and mirrors | No — report issues to the fork maintainer unless the issue also affects this repository |

## Scope

SystemDiskCleaner deletes files and force-terminates processes by design, so
its safety guards are the security boundary. Reports are especially in scope
when they show a way to:

- Bypass the drive-root and critical-system-path deletion guards
  (for example via symlinks, junctions, reparse points, relative paths, or
  path-normalisation tricks).
- Delete protected files such as `pagefile.sys`, `swapfile.sys`, or
  `hiberfil.sys`, or purge a container folder itself instead of only its
  contents.
- Skip or defeat the 10-second safety cancellation window, or make the
  preview list differ from what is actually deleted.
- Terminate processes outside the intended locking-process set, or get the
  script to execute attacker-controlled commands (for example through crafted
  folder names, category entries, or environment variables).
- Escalate privileges beyond the rights the user launched the script with.

Behaviour that is documented in the README — scanning drives, classifying
caches as cleanable, and deleting items the user explicitly selected after
the cancellation window — is intended functionality, not a vulnerability.

## Reporting a Vulnerability

Please do **not** open a public issue for a security vulnerability.

### Preferred method: GitHub Private Vulnerability Reporting

1. Go to this repository.
2. Open the **Security** tab.
3. Select **Report a vulnerability**.
4. Provide the details listed below.

### Fallback method: email

If Private Vulnerability Reporting is not available, email:

**sharmamanojkumar697@gmail.com**

Use this subject format:

```text
[SECURITY] SystemDiskCleaner: <short summary>
```

Do not send vulnerability reports by phone, social media, public issues,
public pull requests, or public discussions.

## What to Include in a Report

- Affected commit hash (or the date you downloaded the script).
- Vulnerability type, such as guard bypass, path traversal, command
  injection, or privilege escalation.
- Clear description of the issue and the security impact.
- Step-by-step reproduction instructions, ideally using a disposable folder
  tree or VM — never test deletion guards against real system paths.
- Proof of concept, sample paths, screenshots, or logs where relevant.
- Environment details: Windows version, PowerShell version (5.1 or 7+), and
  whether the script ran elevated.
- Whether the issue is already public or known to others.
- Suggested fix or mitigation, if you have one.
- Your preferred contact method for follow-up and credit.

Redact real secrets, tokens, passwords, private keys, and personal data from
reports.

## Response Timeline

This is a solo-maintainer project, so timelines are realistic rather than
corporate SLAs.

- **Acknowledgement:** within 5 business days.
- **Initial triage:** within 10 business days.
- **Status updates:** when there is material progress, a fix is available, or
  the assessment changes.
- **Fix timeline:** depends on severity, complexity, exploitability, and
  available maintainer time. Critical issues are prioritised, but no fixed
  remediation SLA is promised.

If you do not receive an acknowledgement within 5 business days, please send
a short follow-up using the same private channel.

## Coordinated Disclosure

Please allow up to **90 days** from the initial report for investigation,
remediation, and release before public disclosure.

Disclosure may be coordinated earlier if:

- A fix is released sooner.
- The issue is already widely public.
- There is evidence of active exploitation and users need immediate defensive
  guidance.

Extensions beyond 90 days may be requested for complex fixes. Public
disclosure should be factual, coordinated where possible, and should avoid
publishing live secrets or personal data.

## Safe Harbor

Good-faith security research is welcome.

I will not pursue or support legal action against researchers who:

- Make a genuine effort to follow this policy.
- Only test on systems and data they own or are explicitly authorised to
  test, using disposable folders or a VM for deletion-guard tests.
- Avoid privacy violations, data destruction beyond their own test data,
  service degradation, denial of service, spam, social engineering, and
  physical attacks.
- Do not access, modify, copy, or retain third-party data.
- Stop testing and report immediately if they encounter credentials, personal
  data, or production data belonging to others.
- Keep vulnerability details private until the coordinated disclosure process
  is complete.

If a researcher is unsure whether an action is permitted, ask privately
before proceeding.

## Out of Scope

The following are generally out of scope unless a report demonstrates
concrete security impact in this project:

- Automated scanner output without a working proof of concept.
- Deletion of items the user selected, after the documented cancellation
  window, behaving as documented.
- Issues that require the user to run a modified copy of the script, or to
  paste attacker-controlled content into their own shell.
- Social engineering, phishing, physical attacks, or attacks against the
  maintainer personally.
- Reports against forks, mirrors, or third-party copies not controlled by
  this maintainer.
- Vulnerabilities only in Windows, PowerShell, or other third-party software
  where there is no exploitable impact through this project.
- Best-practice suggestions without a demonstrated vulnerability.

## Credit

Reporters who follow coordinated disclosure may be credited in release notes
or advisories unless they prefer to remain anonymous.
