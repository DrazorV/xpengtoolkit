# Fork changes and upstream synchronization

This fork follows [xpengtoolkit/xpengtoolkit](https://github.com/xpengtoolkit/xpengtoolkit).
The current baseline is upstream commit `7512cae`, release **0.7.29**.
The 31 December 2026 synchronization includes upstream releases 0.7.22 through
0.7.29: XPENG Data trip, parking and charge segmentation fixes, state-of-charge
based charge energy, per-charge costs, a localized panel with French, a shared
query interval, a diagnostic vehicle-activity sensor, G9 front-passenger seat
heating, and renewal app 0.1.28, which installs upstream's published image
instead of building on the Home Assistant host.

Our contributions have been accepted upstream: command/control work and the card
in [PR #5](https://github.com/xpengtoolkit/xpengtoolkit/pull/5), Android command
corrections in [PR #7](https://github.com/xpengtoolkit/xpengtoolkit/pull/7), card
formatting in [PR #15](https://github.com/xpengtoolkit/xpengtoolkit/pull/15), and
startup I/O/watchdog diagnostics in
[PR #16](https://github.com/xpengtoolkit/xpengtoolkit/pull/16).
They now come directly from upstream's own commits.

The AC current-limit correction released here as **0.6.43** was accepted
upstream and is no longer part of the fork patch; see
[encoding evidence and upgrade notes](CHARGE_CURRENT_ENCODING.md).

Main is current upstream plus one consolidated fork-configuration commit. The
integration, bundled card, renewal server, second renewal-app slot and vendored
sources match upstream; manifest.json differs only in the fork issue-tracker URL.
Fork configuration includes the DrazorV publishing instructions, README banner,
development ignores, this provenance note, and a GHCR workflow that lowercases
the repository owner, with its regression test and documentation. The renewal
app is versioned independently. Original MIT notices, credentials compatibility
and Home Assistant entity IDs are preserved.

At the owner's request, main was aligned on 31 October 2026. Its previous tip,
`92a928b`, and ancestry are recoverable under
`archive/main-before-upstream-sync-20261031`. Earlier archives dated 24 and 29
October also remain. Existing release tags are never moved; release 0.6.35
continues to identify its original tested commit.

On 6 November 2026, the fork configuration was reapplied to upstream 0.6.42.
The previous main tip, `ae9d6fc`, remains recoverable under
`archive/main-before-upstream-sync-20261106`. Published tags and upstream PR
branches were preserved.

The 0.6.43 current-limit fix was consolidated into the fork patch on 6 November.
The previous tip `22cc533` is preserved by release tag `0.6.42` and
`archive/main-before-charge-current-fix-20261106`.

On 10 November 2026, the fork configuration was reapplied to upstream 0.6.46,
dropping the accepted current-limit fix and the card merged from fork PR #28,
which upstream ships identically. The previous main tip, `eb25f5f`, remains
recoverable under `archive/main-before-upstream-sync-20261110`.

On 3 December 2026, the fork configuration was reapplied to upstream 0.6.53,
dropping the vendored `xpeng_api.py` refresh now that upstream ships the same
copy (upstream PR #29). The previous main tip, `cdf0ae9`, remains recoverable
under `archive/main-before-upstream-sync-20261203`.

On 21 December 2026, the fork configuration was reapplied to upstream 0.7.21.
The previous main tip, `75caf5b`, remains recoverable under
`archive/main-before-upstream-sync-20261221` and release tag `0.6.53`. From this
release on, `hacs.json` requires every fork release to carry `xpeng.zip`.

On 31 December 2026, the fork configuration was reapplied to upstream 0.7.29.
The previous main tip, `b8ba965`, remains recoverable under
`archive/main-before-upstream-sync-20261231` and release tag `0.7.21`.

For future synchronization, fetch upstream and inspect both ancestry and actual
file differences. Keep a single consolidated fork patch on current upstream;
drop fixes from that patch once upstream accepts them. Do not accumulate merge
commits for changes upstream has squash-merged under other commit IDs. Before
any requested history realignment, preserve the old tip remotely, verify the
resulting tree and use an explicit expected old SHA when updating main. Preserve
open upstream PR branches and published release tags.

Install requirements-test.txt, then run `python3 tools/run_tests.py`,
`python3 -m unittest discover -s tests` and the reusable vehicle-card tests before
publishing integration changes.
