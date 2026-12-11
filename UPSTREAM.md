# Upstream Management

## Original Repository
https://github.com/thelastoutpostworkshop/ESPConnect

## Nitro Tiki Repository
https://github.com/evildragonr/nitro-tiki-esp-studio

## Branch Strategy
- main: Clean ESPConnect upstream.
- develop: Integrated Nitro Tiki development.
- production: Tested production deployment.
- feature/*: New functionality.
- fix/*: Bug fixes.
- release/*: Release preparation.

## Synchronization Rules
- Preserve original upstream commits.
- Preserve MIT license and attribution.
- Prefer stable upstream releases.
- Record the upstream version and commit used.
- Review upstream changes before integration.
- Test updates before merging into develop.
- Never automatically deploy untested upstream changes.
- Never force-push shared branches.

## Upstream Update Procedure
1. Fetch upstream branches and tags.
2. Inspect upstream release notes and changes.
3. Update main using a fast-forward merge where possible.
4. Create an upstream integration branch from develop.
5. Merge the selected upstream revision.
6. Resolve conflicts and run tests.
7. Open a pull request into develop.
8. Deploy only after approval and validation.

## Customization Strategy
Keep Nitro Tiki features isolated wherever practical
to minimize future upstream merge conflicts.
