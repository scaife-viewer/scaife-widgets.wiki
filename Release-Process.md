# Release Process

- Merge the candidate PR to `master` on github.
- Once merged, pull the new `master` branch to your local machine.
- Update the release version in the repo wherever necessary (at least in `package.json`).
- Commit the new diff containing the updated version with the message: `release new.version.number`.
- `git tag new.version.number`
- `git push origin && git push origin --tags`
- `npm login`
- `npm publish --access public`

## Post-release
- Update the [[Inventory wiki page|Inventory]] to reflect the status of SV widgets.
- Create a new Trello card to track hooking up a widget in `scaife-viewer/scaife-viewer`.

