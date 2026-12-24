# LevelHistory

## The addon

- One `main.lua` serves both Retail and WoW Forever.
- wlh-app reads what the addon saves (the `Characters` table). Raise a change to its shape with the maintainer before making it.

## Releases

- A release is made by pushing an annotated `v<version>` tag. Run `git fetch` first, and put the tag on the merged commit on `origin/main`. Never push a tag without the maintainer's OK.
- The workflow releases plain number tags only, such as `v1.5.1`.
- The tag, the `## Version` in `LevelHistory.toc` and the first numbered heading in `CHANGELOG.md` must match, and be higher than every earlier release.
- Never merge a pull request or push to `main`. The maintainer does that.

## Testing

- The repo has no test suite. Test `main.lua` in Lua 5.1, through `lupa.lua51`, against a stubbed WoW client, and keep the script out of the repo.
- Check every API call and event `main.lua` uses against [Gethe/wow-ui-source](https://github.com/Gethe/wow-ui-source), deprecated aliases included. Use the branch whose `version.txt` matches the patch.

## PTR branches

A patch on a PTR gets its own branch, so it can be made ready while `main` stays matched to what is live.

### Start

1. Run `git fetch`, then branch from `origin/main`. Name the branch for the patch, such as `ptr/12.2.0` or `ptr/forever-1.60.2`.
2. In `LevelHistory.toc`, set `## Version: x.y.z-ptr`, using the next patch number.
3. Add the PTR's interface number and keep the live ones, as in `## Interface: 120107, 120200, 16001`.
4. In `CHANGELOG.md`, add a `## [x.y.z-ptr]` section at the top, above `[Unreleased]`.
5. Open a draft pull request into `main`.

A `-ptr` version is never tagged.

### During the PTR

- Commit to the branch.
- When the maintainer says there is a new PTR build, run the API check under Testing again.
- After each release from `main`, run `git fetch` and merge `origin/main` into the branch. If that release took the branch's number, move up to the next one.
- After each merge, check that the `-ptr` section is still on top and holds only this patch's entries. `git diff origin/main -- CHANGELOG.md` should show nothing but that section.

### Ready

- The API check under Testing has been done for the PTR build.
- The Lua test passes.
- On the PTR client the addon loads with no Lua errors, and its data is saved after logout.
- If `main.lua` changed, the same holds on the other live client (Forever for a Retail patch, Retail for a Forever patch).

### In game

- To try a build, copy `main.lua`, `LevelHistory.toc` and `icon.tga` into `Interface\AddOns\LevelHistory` of the client being tested. For a PTR, pick the client whose version matches the patch: Retail PTRs use `_ptr_` or `_xptr_`.
- The maintainer plays. Read saved data only from the client being tested.
- On a live client, use a test account, never the main one, and put the released build back afterwards.

### Patch day

1. Run `git fetch`, merge `origin/main` in and check again against the live build.
2. Drop `-ptr` from the version, and replace the old interface number with the new one.
3. Rename the CHANGELOG section to the version and date, move anything under `[Unreleased]` into it and remove that heading.
4. Update the requirement in `README.md`.
5. The maintainer marks the pull request ready and merges it, then OKs the tag.
6. Run `git fetch` again and merge `origin/main` into any other open PTR branch.
