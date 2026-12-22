# MTA-STS for tr3mblay.com

Static site and MTA-STS policy endpoint for the Proton Mail MX hosts listed for `tr3mblay.com`:

- `mail.protonmail.ch` (preference 10)
- `mailsec.protonmail.ch` (preference 20)

## Publish with GitHub Pages

1. In this repository, open **Settings → Pages** and configure publishing from the `main` branch, root folder. Save the settings.
2. In your DNS provider, add a CNAME record for `mta-sts.tr3mblay.com` pointing to `tr3mblay.github.io`. Remove any conflicting record for that hostname.
3. Wait for DNS and Pages to provision, then enable **Enforce HTTPS** in **Settings → Pages**.
4. Verify that `https://mta-sts.tr3mblay.com/.well-known/mta-sts.txt` returns the policy below over HTTPS.
5. Publish the DNS TXT record `_mta-sts.tr3mblay.com` with value `v=STSv1; id=2026122201`.

The repository is private. GitHub Pages availability for private repositories depends on the account's plan; if Pages cannot be enabled, make the repository public or use another static host that serves the same files at the custom hostname over HTTPS.

## Policy lifecycle

The initial policy uses `mode: testing` and `max_age: 86400` (one day). Once the endpoint, certificate, and MX records have been verified and mail reports show no delivery issues, change `mode` to `enforce` and update `max_age` gradually. When changing the policy, change the `id` value in the `_mta-sts` TXT record so senders discover the new version.

The `mx` entries must match the MX hostnames published in DNS. If the MX records change, update this policy to match before relying on enforcement.
