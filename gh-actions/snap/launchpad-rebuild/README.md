# Request a Launchpad snap rebuild

Queues a build of an existing Launchpad recipe with [lp-build-snap](https://snapcraft.io/lp-build-snap). Use an ephemeral Ubuntu x64 VM runner with snapd and passwordless `sudo`; the credentials file is left for the runner to discard. The action builds the source ref as seen by Launchpad and does not wait for the build to finish.

## Set up the secret

Use [`lp-shell`](https://documentation.ubuntu.com/launchpad/developer/how-to/operate-launchpad/use-lp-shell) from `lptools` with `launchpadlib` 1.10.16 or newer to save a credentials file without triggering a build:

```bash
LP_CREDENTIALS_FILE=./credentials lp-shell production devel
```

Authorize in the browser with a Launchpad account that can request builds for the recipe, then press Ctrl-D to exit. In GitHub, go to **Settings > Secrets and variables > Actions** and paste the entire `credentials` file into a secret named `LP_CREDENTIALS`. Delete the local file afterward.

## Usage

```yaml
name: Rebuild snap on Launchpad
on: workflow_dispatch
permissions: {}

jobs:
  rebuild:
    runs-on: ubuntu-24.04
    steps:
      - uses: canonical/desktop-engineering/gh-actions/snap/launchpad-rebuild@main
        with:
          snap-name: my-snap-recipe
          credentials: ${{ secrets.LP_CREDENTIALS }}
```

The recipe owner defaults to `desktop-snappers`; `core-channel` and `snapcraft-channel` both default to `stable`. To request one architecture, set both `arch` and `series`. See [action.yaml](action.yaml) for all inputs. The action's only output, `build-request-url`, is the URL printed by `lp-build-snap`.
