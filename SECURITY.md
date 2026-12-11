# Security policy

Thank you for helping keep SightPress and the people who use it safe.

## Supported versions

SightPress is before version 1.0. Security fixes go into the latest release of each package. Please update to the
latest release before you report a problem.

| Package | Versioned | Gets security fixes |
| --- | --- | --- |
| `core`, `skeleton` and `docs` | together, with the same version | 0.6.x |
| `module-interface` | on its own, with strict semantic versioning | 0.7.x |
| `theme-interface` | on its own, with strict semantic versioning | 0.4.x |
| `theme-default` | on its own | 0.4.x |
| `module-template` and `theme-template` | on their own | 0.2.x |
| Any older version | | No |

A problem found in a released version is fixed in a patch release on its line (for example core 0.6.1). Once a new
version comes out, such as core 0.7, the one before gets no more fixes. The
[supported versions page](https://docs.sightpress.org/latest/security/supported-versions/) is kept up to date with
every release, and says how fixes are released and announced.

## Report a vulnerability

**Never report a security problem in a public issue, discussion or pull request.**

Report it privately, in whichever way suits you:

- on GitHub: open [core's security page](https://github.com/sightpress/core/security) and choose **Report a
  vulnerability**. Use core for any part of SightPress; we move the report if it belongs to another repository; or
- by email to <security@sightpress.org>, in any accessible format.

Please tell us:

- what the problem is and what someone could do with it;
- how to reproduce it, step by step;
- the version of SightPress and, if you know them, the PHP version, the database and the web server.

Test only on an installation of your own. The
[scope for security testing](https://docs.sightpress.org/latest/security/scope/) says what is in scope, what isn't,
and how to test.

## What happens next

1. We acknowledge your report within **5 working days**.
2. We check the problem, tell you what we found and agree a date to publish a fix.
3. We fix it, release the fix and publish a security advisory. With your permission, we thank you by name.

Please give us a reasonable time to fix the problem before you tell anyone else about it.

## More about security

The [security pages of the documentation](https://docs.sightpress.org/latest/security/) explain how SightPress
protects websites and what the people who run it must do themselves. For a guide without technical words, see
[Report a security problem](https://docs.sightpress.org/latest/how-to/report-a-security-problem/).
