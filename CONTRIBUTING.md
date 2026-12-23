# Contributing

Send pull requests against `main`. The CI check must pass. AI agents also
read [AGENTS.md](AGENTS.md).

This repository supports the Radxa Cubie A7S only: we have no other board,
and do not ship what we cannot test. Support for another board, such as the
A7A or A7Z, belongs in a fork, or in mainline.

## Pull requests

- One topic per pull request, nothing unrelated.
- Fix the cause. A workaround is fine only where the cause is out of reach,
  and then the patch text names it.
- Say what was tested, on which board and revision, with which boot chain
  and boot parameters, and what was not tested. That it builds or boots
  proves only that. Show the effect: what the board does without the change
  and with it.
- Every patch builds on its own, in series order, and adds no warning with
  `A7S_W1=1` (README).
- README, INSTALL and the comments in `patches/series` change with the code.
- If AI was used, say which tool and model, and for what. You have read the
  change and can answer questions about it.
- No passwords, keys or private addresses in patches or logs.
- Say that your contribution may be published under GPL-2.0-only, or under
  the license the changed file names.

## Patch format

Patches follow the kernel's
[submitting-patches](https://docs.kernel.org/process/submitting-patches.html)
rules and its guidance on
[AI assistance](https://docs.kernel.org/process/coding-assistants.html),
with one deliberate difference:

- **No `Signed-off-by` on our patches.** The DCO needs a human who can
  vouch for the code, and nobody can for AI-written code. So the patches
  are not upstreamable as they are. For yours, see "Patches you contribute".

## AI disclosure

Mainline removed the `Assisted-by` tag on 2026-10-13 (commit
1e035297ffdadf2184c3c773b8c098e372324aaf). We do the same: new patches
carry no `Assisted-by`. Older patches still carry `Assisted-by: LLM
[tool...]` and are left as they are; `scripts/patch-check.py` accepts it on
our patches but no longer requires it, and reports their count in one notice.

The use of AI is disclosed in the [README](README.md) and in the text of
the pull request. A patch sent upstream says which tool was used for what
in the cover letter or below the `---` line, as
[generated-content](https://docs.kernel.org/process/generated-content.html)
asks. An AI is never named in `Signed-off-by`, `Co-developed-by`,
`Reviewed-by`, `Tested-by` or `Co-Authored-By`.

## Our patches

```
From: Norman Herms <dockseed@proton.me>
Subject: [PATCH] <subsystem>: <what it does, imperative>

<What goes wrong on the hardware.>

<What the change does and why it is correct.>

<What it leaves out, if anything.>

Tested on Radxa Cubie A7S: <what was run and what was seen>.
```

If it cannot be tested: `Tested on Radxa Cubie A7S: not tested; <why>.`

- No `Tested-by` or `Reviewed-by`: both name a person. The test goes into
  the "Tested on" line.
- Technical content only: no logs, no debugging history, no references
  outside this repository. A number is fine where it shows the behaviour
  the patch is about.
- As short as the change allows. A long description often means the
  patch should be split.
- Wrap at 75 columns. Subject prefix as for the files touched.

## Patches you contribute

As ours, with these differences:

- `From:` is you, with a name and address you want to see published.
- Add your `Signed-off-by` if you can certify the
  [DCO](https://docs.kernel.org/process/submitting-patches.html#sign-your-work-the-developer-s-certificate-of-origin)
  for the patch. If you cannot, for example because an AI wrote it, leave it
  out. Nobody adds it for you.
- The "Tested on" line names the board the patch ran on. It says what was
  run and seen, and any boot parameter or firmware the result depends on.
- The comment in `patches/series` says `contributed, not posted` instead of
  the upstream state and lore link.

## Patches from upstream

Posted on a mailing list or applied by a maintainer. Kept as posted, or as
the maintainer applied it. Tags given on the list may be added, as `b4`
does; nothing else changes. If we had to adapt one, a note goes before the
tags; no `Assisted-by` is added (older patches carry one after the tags,
and stay so):

```
[ adapted to <kernel version>: <what changed and why> ]
Signed-off-by: <original author>
```

## Series

One directory in `patches/` per upstream series, as it was or would be
sent. Order in `patches/series`: bindings, drivers, device tree, then
`arm64: defconfig`. Other authors' series before ours where the
dependencies allow it. A comment above each series gives author, version,
upstream state and lore link.
Once a series is in the kernel we build on, its directory goes.

## Kernel configuration

Each series that needs an option ends with a patch
`arm64: defconfig: Enable <what>`. Options are modules
(`=m`) unless the board cannot boot without them or the driver has no
device that would load a module. Distribution options (firewall, zram,
debug tools) do not belong here: they go into
`config/kernel-config.assert`, with their reason. After either change,
write `config/a7s_defconfig` again (README, "Configuration").

## Mainline rules

- Mainline frameworks only: clocks in `drivers/clk/sunxi-ng/`, pins in
  `drivers/pinctrl/sunxi/`, everything else in its subsystem. No `#ifdef`
  per SoC or board.
- Every hardware value has a source: user manual, datasheet, schematic or
  a measurement on the board. Name it by section or page, do not quote it.
  Where the hardware reads something else than the manual says, the hardware
  counts. What is not verified is marked, e.g. "upper bound, not measured".
- Vendor code is a reference, not a source. A value from it is a hint to
  verify, as is a value from the tree of another board. Do not copy vendor
  code, and take nothing from vendor binaries. A patch that follows the
  vendor kernel says where it differs.
- Every new `compatible` has a dt-schema binding, in a patch before its
  users. Run `make dt_binding_check` and `make dtbs_check` before you
  send; they should report nothing new
  ([maintainer-soc](https://docs.kernel.org/process/maintainer-soc.html),
  [bindings](https://docs.kernel.org/devicetree/bindings/submitting-patches.html)).
  The CI does not run them.
- SoC in `sun60i-a733.dtsi`, the board in `sun60i-a733-cubie-a7s.dts`.
- A device tree change that older kernels cannot handle says so
  ([ABI](https://docs.kernel.org/devicetree/bindings/ABI.html)).

## Canonical form

Each patch file must be byte-identical to the output of this command
(git 2.47 as in `build-env/`, no `diff.*` or `format.*` settings):

```
git format-patch -1 --stdout --zero-commit --no-signature --abbrev=12 <commit>
```

`scripts/patch-check.py` applies the series to the pristine tarball,
exports each commit again and reports any byte that differs. It also
checks the tag rules, runs `checkpatch.pl --strict` on our patches and on
contributed ones, and looks up every upstream commit they name in
torvalds/linux on git.kernel.org: the id must name one commit, and a quoted
subject must be its subject. A patch by another author counts as contributed
when the comment above its series has no lore link. See the README for how to run it.
