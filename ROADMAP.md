# Roadmap

Add items under **Up next** in priority order — the top unchecked item is done first.
Each item needs a title and acceptance criteria (how you'd know it's done).

    - [ ] **Short title**
      - Acceptance: concrete, testable statement
      - Acceptance: another one
      - Notes: optional context, constraints, or ideas

Rules for every item: `python -m pytest` passes. Retention only ever touches `magpie-<THIS MACHINE>-<timestamp>.7z`;
never prune a destination whose upload failed (except the `prune_before_upload` opt-in); never log the password;
`config.json` and `.env` stay git-ignored with their examples current. No deploy: it runs from this folder through
Task Scheduler. Open questions are at the end of this file.

## Up next

## Ideas / later

<!-- Unprioritized ideas. Move them to "Up next" when ready. Each can carry a one-line "done when". -->

## Open questions

<!-- Numbered decisions still to make. Items refer to them by number. -->

## Elsewhere (not in this repo)

- Magpie's home page and privacy policy (linked from the Google consent screen): the Whitesberg repo,
  `site/magpie/`.

## Done

<!-- - [x] **Title** (YYYY-MM-DD): what was built, how it was checked, anything left for later. -->
