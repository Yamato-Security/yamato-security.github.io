# Administer the organization CLA

CLA Assistant collects signatures for the [organization agreement](CLA.md). The [organization signing Gist](https://gist.github.com/Shirofune-Security/3b88eda8200e0dafd2d04bb980d7ab88) is linked to Yamato-Security, so one signature counts in every organization repository. Keep **Share this Gist** off for the organization link. CLA Assistant comments on each pull request and sets the `license/cla` status. Nobody needs to register signatures in a file.

## Review signatures

1. Use the CLA Assistant dashboard to view or privately export signed records. Do not commit the export.
2. For a signature made for a legal entity, check the rights holder, the signer's capacity and authority, and the covered GitHub accounts. Get supporting authorization privately. A new rights holder needs its own signature even when it uses an account that has signed before.
3. For a separate written acceptance (CLA section 8), verify the signer's authenticated account, rights holder, authority and covered accounts. Retain the signed copy, timestamp, full terms, immutable commit link and supporting documents in restricted storage, and note on the pull request that the acceptance is on file, without personal details.
4. Earlier project-only signatures stay with their original records. Never infer consent from a merge, old checkbox, bot status or repository transfer.

## Before merging a contribution

1. Check that `license/cla` has passed, or that a written acceptance is on file.
2. Look for authors that the status does not cover, such as `Co-authored-by` trailers, patches posted in issues and code copied from other contributors. Make sure their rights holders have accepted the agreement.
3. Review ownership and third-party material independently of a green check: the source, license and required notices, as CLA section 5 requires.

## Contributions to private projects

Before acceptance, identify a public archive and an OSI-approved license for the accepted source if the repository stays private. Check publication rights, remove confidential context with the contributor's agreement, and keep a record of the exact accepted version and its public URL. If the contribution cannot be published lawfully, resolve that before merging. Review earlier covered contributions when accepting a historical signature. Do not automatically mirror private repositories, PRs, or history.

## CLA Assistant settings

The organization is linked to the organization agreement Gist, with an empty repository exclusion list. Grant the GitHub App access to every repository that should be checked. A separate link on a repository takes precedence over the organization link, so retire any older repository link and confirm that the repository's signing page shows the organization Gist and revision. Test the status on a real contributor's PR before relying on it, including in a private repository.

- To block merges, require the `license/cla` status from CLA Assistant through repository or organization rulesets. Confirm protection, app access and delivery on a test PR.
- Bots that commit, such as Dependabot, can go on CLA Assistant's allowlist. Don't allowlist human contributors.
- Editing the Gist creates a new CLA version, and CLA Assistant then asks contributors to sign again. For a revised agreement, publish the new exact terms in [CLA.md](CLA.md), update the Gist and request fresh acceptance. Preserve earlier Gist revisions, records and verified evidence.

## Protect the agreement

Require pull requests and code-owner review for this repository's default branch in GitHub settings. The CODEOWNERS file requests review of the agreement and its instructions. Code ownership alone does not block a direct push.
