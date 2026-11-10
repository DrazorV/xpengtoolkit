# Development notes for DrazorV/xpengtoolkit

This is DrazorV's development fork of xpengtoolkit/xpengtoolkit. The user has
authorized publishing fixes, PRs and releases to this fork. Publish as DrazorV;
the upstream maintainer's machine-specific xpengtoolkit identity rule does not
apply to this fork. Never push to the upstream remote without a separate request.

- Use codex/ branches and PRs targeting this fork's main branch.
- Keep main on current upstream plus one consolidated fork patch; see docs/FORK_CHANGES.md.
  For a requested history realignment, archive the old tip remotely, verify the
  tree, and update main with an explicit expected-SHA lease rather than a normal
  PR merge. Preserve release tags and open upstream PR branches.
- Run `python3 tools/run_tests.py` before merging. Tests run in separate processes.
- Test dependencies: `python3 -m pip install -r requirements-test.txt`.
- Preserve domain xpeng, existing unique IDs and config-entry compatibility.
- Never commit credentials, certificates, captured vehicle traffic or local IDE metadata.
- Preserve the original MIT notice and record upstream provenance.
- The integration and credential renewal app are versioned independently. Integration
  releases must match custom_components/xpeng/manifest.json. Do not change the
  renewal app's vendored copy without tools/sync_renew_vendor.py and its tests.
- Attach xpeng.zip to every release: hacs.json sets `zip_release: true`, so HACS and
  the Marketplace cannot install a release without it. Build it from the tagged
  commit with `python3 tools/build_release_zip.py --version <version>` (writes
  `dist/xpeng.zip`) and pass that file to `gh release create`.
- A renewal app version bump needs a matching plain `## <version>` entry at the top of
  xpeng_renew/CHANGELOG.md and its identical copy in xpeng_renew_2/; the image workflow
  checks it. Both app slots install upstream's published image (`image:` in config.yaml).
- Changes to command encodings require vehicle evidence. A successful publish or
  acknowledgement is not confirmation that a physical setting changed.

## Upstream translation conventions

- Keep translations/en.json and strings.json identical, with the same 360 leaf keys in every language.
- Run python3 tools/check_translations.py and python3 tests/test_translations.py after translation changes.
- Set entity translation keys rather than _attr_name; keep English entity IDs through entity_names.py.
- Follow docs/TRANSLATIONS.md when adding or translating entities.
