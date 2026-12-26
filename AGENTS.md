# AutoCompletion with Voice contributor guide

This Kodi add-on extends keyboard suggestions with dictation and optional voice commands.
Keep the add-on ID `plugin.program.autocompletion` in `addon.xml`, Kodi URLs and ZIP paths.
The repository name includes a `-voice` suffix that the installed add-on does not use.

- `default.py` opens settings or signals `voice_keyboard_activate` on window 10000.
  `plugin.py` supplies list items to skins using the vendored `lib/vendor/AutoCompletion.py`.
  Preserve query parameters, item properties and settings IDs. Update `resources/settings.xml`
  and the corresponding `resources/language/` strings together.
- `service.py` starts with Kodi. Trace activation through `VoiceService`, `lib/audio_capture/`
  and `lib/stt/` to text injection or `lib/voice_commands.py`. Keep optional dependencies
  isolated so an unavailable backend does not break keyboard suggestions. Use Kodi logging
  for actionable failures. Keep credentials, recordings, transcripts, watch history,
  machine paths and private infrastructure out of logs, commits and GitHub posts.

## Setup and validation

Run from a clean checkout with Python 3.12 to match the release workflow. Kodi provides
`xbmc.python` 3.0.0 as declared in the manifest. Offline tests use `tests/kodi_stubs.py`
and a local `printf` executable. They need no Kodi install, remote or provider keys.

- **Fast check** — `python3 -m compileall -q default.py plugin.py service.py lib`.
- **Targeted BLE regression** — `python3 -m unittest discover -s tests -k TestBtmonAndPushToTalk -v`.
- **Full offline suite** — `python3 -m unittest discover -s tests -v`. Check the test count.
- **Packaging** — `python3 scripts/build_zip.py --output-dir "$(mktemp -d)"`. Use a new
  output directory outside the checkout. The builder walks the source tree and can include
  untracked files. Inspect the archive for one add-on ID directory, its manifest and assets.
- **Live integration** — follow `tests/e2e/README.md` only with authorization in a disposable
  Kodi 21 VM. Setup, seeding and reset change the test profile. The rig replays simulated
  remote frames but uses paid ElevenLabs and Anthropic calls. Supply keys privately.
  Regenerate speech fixtures with `tests/e2e/encode_utterance.py` on macOS. Report real
  remote testing separately. BlueZ capture uses `busctl`, `dbus-send` and `btmon`.
- **Release** — `.github/workflows/release.yml` runs on `v*` tag pushes only. No PR or main
  push workflow runs the tests. Tag only with explicit release authorization. Match the
  version after `v` to `addon.xml` and update `changelog.txt`. Hyphenated versions route
  to prerelease. Preserve draft asset upload before publication and the best-effort Kodi
  repository notification.

## Code Review Rules

Report concrete regressions with the triggering input, affected path, impact and missing test.

- Check dictation with a keyboard open and command routing with fullscreen playback over
  a hidden Bingie search window. Flag stale window checks that redirect speech or execute
  commands while editing text.
- Trace remote-specific ATVV discovery, notification readiness and split `btmon` payloads.
  Check two devices sharing an ATT handle. A handle alone cannot identify a remote.
  Flag dropped first frames during Kodi calls, duplicate MIC_OPEN on retries, incorrect
  ADPCM frame state or nibble order, and capture or subprocesses left running on abort.
- Treat provider output as untrusted. Flag actions outside the allowlist, unvalidated
  arguments reaching Kodi builtins or JSON-RPC, and writes to the user's MyVideos database
  from `lib/watch_history.py`. Check resume behavior with missing or stale bookmarks.
- Check that release ZIPs contain the expected version and paths. Flag credential leakage,
  changes to runner selection or action pinning, and publication before the ZIP is attached.

## Development Workflow and Definition of Done

Apply the Appz4Fun lifecycle to every repository change, including docs, dependencies, fixes,
features, refactors and performance work. Respect explicit narrower scope such as local-only,
review-only, no merge or no deployment. Within authorization own delivery end to end. Decide
routine matters independently and continue through waits, corrections and verification.

1. **Claim before implementation.** Search GitHub issues, existing work, branches and PRs.
   Coordinate with the current owner and avoid duplication. Reuse an appropriate issue or create
   one with a meaningful title, problem, expected behavior, acceptance criteria and reproduction
   steps for bugs where applicable. Comment that you are working on it. Claim only the current
   queue item and reference it throughout delivery.
2. **Start current.** Inspect `git status`, preserve all unrelated and uncommitted work, fetch
   origin and create a dedicated branch following repository naming conventions from the latest
   `origin/main`. Isolate concurrent or unrelated work in a separate worktree. Never interfere
   with another contributor's branch or push development changes directly to main.
3. **Plan and implement.** Check acceptance criteria against the implementation, tests, downstream
   dependencies and compatibility risks. For complex work plan implementation and validation first.
   Fix the root cause. Follow existing architecture and conventions with straightforward, maintainable
   production code. Avoid unrelated refactors and unnecessary dependencies. Preserve compatibility
   unless a break is explicitly authorized. Handle edge cases and failures, preserve observability,
   privacy, security and data integrity, update affected docs and examples and remove debug code.
4. **Validate locally.** Run applicable formatting, lint, static and type checks, builds, unit,
   integration, end-to-end, regression, coverage, platform and performance checks above or in the
   affected component. Add or update tests. For bugs reproduce and show the regression test failing
   before the fix where practical, then passing. Test features with normal, invalid, boundary and
   failure inputs and existing integrations. For performance compare baseline and candidate with
   equivalent hardware and inputs, measure improvement and check correctness and resource use.
   Investigate unexpected failures, distinguish pre-existing problems, fix regressions and rerun
   affected checks. Report skipped, unavailable and failed checks accurately.
5. **Self-review before committing.** Read the entire diff against acceptance criteria. Check for
   unintended behavior, unrelated files, sensitive data, generated artifacts and missing tests or
   documentation. Run `git diff --check` and correct issues. Stage only task changes.
6. **Commit and publish.** Use descriptive messages following repository conventions. Sign commits when
   configured or required. Push the branch to GitHub and verify the expected remote commits
   and head. Never overwrite anyone else's work.
7. **Open a focused PR to main.** Use a descriptive title and link the issue. Explain the problem,
   implementation, architectural decisions, validation, compatibility and remaining risks. Include
   measurements for performance work and screenshots or demos for visual changes.
8. **Obtain independent review.** Request Codex review on the published head unless automatic or
   existing review already covers it or is running. Avoid duplicate requests. Run review and CI
   concurrently when practical. Wait for completed review and verify the exact SHA. Self-review,
   timeouts and silence never count. Only if Codex is demonstrably unavailable, malfunctioning or
   out of tokens, use an independent cleanroom reviewer in a fresh context. Give them the original
   issue and criteria. Have them read applicable instructions, inspect the full changes, surrounding
   code and tests, independently assess correctness and regressions and report actionable findings
   without the implementer's conclusions. Record the fallback reason and results in the PR.
9. **Address every human and automated comment.** Investigate each. Fix valid findings, add
   regression coverage where applicable, revalidate, commit and push, then reply directly explaining
   the fix. Verify disputed behavior and reply with supporting evidence. Resolve each thread only
   after addressing it. Acknowledge general comments even when GitHub offers no resolution control.
   After each push verify the remote head, obtain fresh independent review and repeat until the
   latest revision is reviewed, all findings addressed, all comments answered and all threads resolved.
10. **Require green CI/CD.** Monitor every applicable check to successful completion. Read actual
    failure logs, investigate flakiness instead of blind retries, fix causes, revalidate and push
    corrections through review. Resume after monitoring timeouts. Never weaken tests, skip required
    checks or bypass protections or approvals.
11. **Recheck immediately before merge.** Fetch origin, verify the branch includes latest main
    and check for conflicts. If main moved, update the branch, resolve conflicts carefully, rerun
    affected local checks and repeat publication, independent review and CI. Repeat if another PR
    lands first. Confirm the current head is the reviewed and validated SHA, all feedback is handled,
    checks are green, required approvals and protections are satisfied and the PR is mergeable.
12. **Squash through GitHub.** Use server-side Squash and merge into main via GitHub UI, API or CLI
    with a meaningful title and description. Never squash locally, push a local merge to main or
    use administrative overrides. Confirm GitHub reports the PR merged.
13. **Verify delivery.** Record the squash SHA, fetch remote main and verify the commit, GitHub
    signature and expected content there. Monitor applicable post-merge workflows through success.
    Investigate and address failures through this workflow. Do not initiate extra deployments
    outside scope or claim deployment without verifying it.
14. **Close the issue.** Even after automatic closure, comment on the original issue with the
    change, cause where relevant, how it works, validation results, behavior or performance impact,
    PR link, squash SHA and follow-ups. Close it after verification and confirm closed status.

### Definition of Done

Check every applicable item before declaring delivery complete.

- [ ] Issue identified and claimed by comment. Dedicated branch started from current main.
- [ ] Implementation and acceptance criteria complete. Tests and docs updated as needed.
- [ ] Local validation passed and entire diff self-reviewed. Commits pushed and PR linked.
- [ ] Latest head independently reviewed. Findings addressed, comments answered and threads resolved.
- [ ] Latest main included, CI/CD green, protections and required approvals satisfied.
- [ ] GitHub squash merged, SHA and changes verified on remote main and post-merge checks passed.
- [ ] Completion posted and issue confirmed closed.
- [ ] Final report delivered with issue and PR URLs, changes, tests and results, independent review
      outcome, findings and resolutions, CI/CD status, squash SHA, merge verification, issue status
      and remaining limitations or follow-ups.

If genuinely blocked, report completed work, the blocker, attempts, remaining work and required
intervention. Keep ownership through routine waits and never report incomplete work as done.
