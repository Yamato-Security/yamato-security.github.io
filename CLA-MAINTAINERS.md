# Administer the organization CLA

The [organization signing Gist](https://gist.github.com/Shirofune-Security/3b88eda8200e0dafd2d04bb980d7ab88) is linked to Yamato-Security. Keep **Share this Gist** off for the organization link.

## Verify and register an acceptance

1. Verify the signer's authenticated account, rights holder, authority, affected GitHub accounts and earlier submissions. Retain the signing event, timestamp, full terms, immutable commit link, Gist revision and supporting documents in restricted storage. Use the CLA Assistant dashboard to view or privately export signed records. Do not commit the export.
2. Verify that the acceptance covers the organization, both public and private projects, and the exact version in [CLA.md](CLA.md). Earlier project-only signatures stay with their original records. Never infer consent from a merge, old checkbox, bot status, or repository transfer.
3. Add one reviewed entry to [cla-signatures.json](cla-signatures.json) for the verified rights holder and accounts. Use the existing schema below. Use an opaque private evidence reference for private records. Never store legal names, email addresses, screenshots, or private repository names here. Check the full SHA-256 of the raw agreement bytes. A GitHub numeric account ID is stable across username changes. A new rights holder needs separate authorization even when using a previously verified account.
4. Ask the contributor or a maintainer to comment `/cla recheck` on pending PRs that use the separate `cla/required` gate. Scheduled checks can also pick up updates. Review ownership and third-party rights independently of a green check.

Example entry (illustrative only):

```json
{
  "record_id": "org-2.0-EXAMPLE",
  "cla_version": "2.0",
  "cla_sha256": "<64 lowercase hex digits from sha256sum CLA.md>",
  "github_user_ids": [123456],
  "github_logins": {"123456": "example"},
  "verified_by_github_user_id": 789012,
  "verified_at": "2026-12-04T00:00:00Z",
  "evidence_ref": "private:EXAMPLE"
}
```

## Contributions to private projects

Before acceptance, identify a public archive and an OSI-approved license for the accepted source if the repository stays private. Check publication rights, remove confidential context with the contributor's agreement, and keep a record of the exact accepted version and its public URL. If the contribution cannot be published lawfully, resolve that before merging. Review earlier covered contributions when accepting a historical signature. Do not automatically mirror private repositories, PRs, or history.

## Connect CLA Assistant

Export the previous repository-specific signing records privately **before** changing any links. Link the organization to the organization agreement Gist in CLA Assistant, with an empty repository exclusion list. Grant the GitHub App access to the intended repositories. The organization link already shares signatures within the organization. A separate link on a repository takes precedence, so retire each older repository link after verifying organization inheritance on another repository. Confirm at least two distinct repository signing pages resolve to the same organization ID, Gist and revision. Test the status on a real signed contributor's next PR, including a private repository before relying on private enforcement.

The hosted status and the existing GitHub Actions status `cla/required` are separate. Retain existing required checks during migration. To block merges on additional repositories, require the observed CLA status from the correct app through repository or organization rulesets. Confirm protection, app access, and delivery on a test PR. For a revised agreement, publish the new exact terms and request fresh acceptance. Preserve earlier Gist revisions, records and verified evidence.

## Protect the registry

Require pull requests and code-owner review for this repository’s default branch in GitHub settings. The CODEOWNERS file requests review of the registry, agreement and signing instructions. Code ownership alone does not block a direct push. Reviewers must verify evidence before approving a registry change.
