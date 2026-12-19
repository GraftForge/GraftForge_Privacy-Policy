# Privacy-site deployment

The privacy site is independent of the storefront. It is static HTML and assets, served by GitHub Pages at https://privacy.graftforge.games/. No npm build or Cloudflare Worker deployment is involved.

## One-time setup

1. Review `.github/workflows/promote.yml`. Install it in `GraftForge/GraftForge_Privacy-Policy` by first fetching both remotes, checking that production main is an ancestor of staging main, and fast-forwarding production main to the reviewed staging revision. Do not force-push. This initial push needs the owner's approval because it changes a privileged workflow and may trigger the existing Pages publishing source.
2. In the production repository, create Actions secret `STAGING_READ_TOKEN` using a fine-grained token owned by GraftJ80 with Contents: read access only to `GraftJ80/GraftForge-Privacy-Policy-Staging`. No production write token is stored in staging.
3. In production Settings > Pages, select GitHub Actions as the publishing source. Retain the existing custom domain `privacy.graftforge.games` and HTTPS configuration. Check the `github-pages` environment permits production main and preserve any required approvals.
4. Qualify the workflow once in production.

## Routine releases

After reviewing and approving the policy changes on staging main, open production Actions > Promote privacy staging and publish > Run workflow (main). This is the explicit publishing action.

The workflow validates the expected static pages, routes, deletion anchor, custom domain and public assets, packages a fixed allowlist, promotes the exact validated source revision without rewriting history, then deploys the verified artifact with GitHub Pages. Internal project metadata and review documents are not included in the hosted artifact; the source history and files already present in the public production Git repository remain public. The allowlist must be reviewed when adding future pages or assets.

Changes under `.github/workflows` require separate manual installation in production. The workflow does not run in staging. It does not validate substantive legal or SDK disclosures; owner review remains required.

The workflow verifies byte-for-byte equality of the three deployed HTML pages. If a live check or Pages deployment fails after promotion, production main may be ahead of the deployed site; resolve the failure and rerun. Check https://privacy.graftforge.games/one-more-zero/#data-deletion after publishing.

The initial workflow and live deployment have not been executed as part of the staging change.
