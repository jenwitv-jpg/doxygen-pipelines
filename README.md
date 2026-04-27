# DevOps Engineer Homework — Notes

This branch holds the answers for TaskD. The pipelines themselves live on
sibling branches in the same repository:

- `TaskB` → PipelineB Jenkinsfile (build doxygen HTML from RepoA)
- `TaskC` → PipelineC Jenkinsfile (extends B, also runs the parser)
- `TaskD` → this README

The two helper repositories the pipelines clone:

- **RepoA** — https://github.com/jenwitv-jpg/grpc (fork of `grpc/grpc`)
- **RepoC** — https://github.com/jenwitv-jpg/doxygen-warnings-parser

Jenkins itself I ran locally in Docker. The `Dockerfile` I used is based on
`jenkins/jenkins:lts-jdk17` with `doxygen`, `graphviz`, `python3`, `pip` and
`git` apt-installed on top, so every executor has the same toolchain
without me having to configure tools per-job.

---

## How I tested the pipelines

For each pipeline I went through the same loop: push the Jenkinsfile to its
branch, point a Pipeline-from-SCM job at it, hit *Build Now*, then watch
the Console Output stage by stage. If a stage failed I tweaked the
Jenkinsfile, pushed again, and re-ran.

For **PipelineB** the success criteria was just "is `doc.tar.gz` archived
on the build page and does it open as a doxygen HTML site". The artifact
came out to about 93 MiB on the grpc fork, and `tar -tzf doc.tar.gz | head`
showed a recognisable `html/index.html` plus the usual doxygen support
files.

For **PipelineC** I checked three things on top of that:

- `doxygen-warnings.log` is non-empty. This one is easy to miss because
  doxygen still exits 0 even if `WARN_LOGFILE` is misconfigured — you have
  to actually look at the file, not at the return code.
- `warnings.csv` starts with the literal header `Line,File,Message`.
- The CSV row count is *less* than the raw log line count. That's the
  proof the parser is filtering out noise rather than copy-pasting the
  log into a CSV with three empty columns.

I also re-ran each pipeline twice to confirm idempotence. Each run does
`rm -rf repoA repoC` before cloning so the second build cannot accidentally
inherit state from the first — important because `doxygen -g` will not
overwrite an existing Doxyfile by default.

---

## How I tested RepoC (the python parser)

`parser.py` only depends on the standard library, so testing is just
`pytest`. The test file (`tests/test_parser.py`) covers three layers:

The regex itself, in isolation. There's a specific case for a Windows-style
path with a drive letter, because `C:\repo\file.cpp:42:` contains two
colons and a greedy regex would happily grab the wrong one. The lazy
quantifier in the file-path group is what makes that case work, so I
wanted a test that breaks if someone "simplifies" it later.

The negative cases — blank lines, banner lines, indented continuation
text, doxygen-level messages with no file path — go through a parametrised
test so each rejection shows up as its own line in the pytest output.

End-to-end: write a small fixture log file to `tmp_path`, run
`parse_warnings` and `write_csv`, then read the CSV back. This also
exercises the CSV escaping (one of the test rows contains a comma in the
message, and the assertion checks that csv writer quoted it).

To run them:

```bash
cd RepoC
pip install -r requirements-dev.txt
pytest -v
```

As a final sanity check beyond the unit tests, I also ran the parser on
the real `doxygen-warnings.log` produced by PipelineC and skimmed the
output CSV in a spreadsheet. If the columns were misaligned or the regex
were wrong, that would jump out visually in a way unit tests can miss.

---

## RepoA-doc contains binaries — what is the advantage of LFS?

`doc.tar.gz` is ~93 MiB on a single build. If we committed every build's
artifact straight into a git repository, two things hurt:

Git stores binaries inline in its object database, and every clone pulls
every version of every binary forever. After ten builds the repo would be
nearly a gigabyte to clone, even if you only need the latest doc. Worse,
git's delta compression buys you almost nothing on already-compressed
binaries (they look like noise to the deltifier), so each new version
stacks rather than packs.

Git LFS replaces the tracked binary in the working tree with a small text
pointer — basically a hash and a size — and stores the actual blob on a
separate LFS server. A clone only downloads the pointers; the blobs are
fetched on demand. GitHub also bills LFS storage and bandwidth as a
separate quota from the main repo, so heavy artifacts don't push the
"normal" git operations into degraded territory.

Reference: https://git-lfs.com/

---

## How to enable LFS on this repo (and easier alternatives)

**The git way.** Install `git-lfs` first (`brew install git-lfs` on macOS,
`apt install git-lfs` on Debian/Ubuntu, official installer on Windows),
then in the repo:

```bash
git lfs install                   # once per user account
git lfs track "*.tar.gz"          # add patterns you want LFS-managed
git add .gitattributes
git commit -m "track tar.gz with LFS"
git push
```

From there on, any new commit that adds a matching file routes through
LFS automatically. Files that were already committed *before* you enabled
LFS stay as ordinary git objects — to migrate them you need

```bash
git lfs migrate import --include="*.tar.gz"
```

which rewrites history, so coordinate with anyone else on the repo before
running it.

References:
- https://git-lfs.com/
- https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage

**The easier alternatives.** For *build artifacts* specifically, I would
not reach for LFS in real life. A few options that are usually a better
fit:

The simplest is just don't commit the artifact at all. Jenkins already
archives `doc.tar.gz` per build with build-number metadata and a
retention policy — that's exactly what `archiveArtifacts` is for, and
it's how the homework is set up. Anyone who needs the doc grabs it from
the build page.

If you want it pinned to a git ref, **GitHub Releases** lets you attach
binaries to a tag. Release assets sit outside repo storage and are
designed for shipping artifacts.

For larger scale or cross-host portability, **object storage** (S3, GCS,
Azure Blob) with a versioned bucket is cheaper than LFS at any meaningful
size and doesn't tie the artifact to a particular git host.

LFS earns its keep when the binary genuinely belongs in the repo's
history — a logo file, a checked-in third-party tool, test fixtures that
must be byte-identical across clones. For CI build output, "store it
somewhere else and link to it" is almost always the cleaner answer.
