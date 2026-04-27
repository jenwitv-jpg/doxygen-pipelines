# DevOps Engineer Homework

This repo contains my answers for the homework. Each task is on a separate branch:

- `TaskB` - Jenkinsfile for PipelineB
- `TaskC` - Jenkinsfile for PipelineC
- `TaskD` - this README

Other repos used by the pipelines:

- RepoA: https://github.com/jenwitv-jpg/grpc (fork of `grpc/grpc`)
- RepoC: https://github.com/jenwitv-jpg/doxygen-warnings-parser

I run Jenkins in Docker on my laptop. The image is based on
`jenkins/jenkins:lts-jdk17` and I install `doxygen`, `python3`, `pip`,
and `git` on top of it. So every build has the same tools available.

## How I tested the pipelines

For each pipeline, I do these steps:

1. Push the Jenkinsfile to the branch (TaskB or TaskC).
2. Create a new "Pipeline" job in Jenkins. Choose "Pipeline script from SCM" and point to the branch.
3. Click "Build Now".
4. Open Console Output to see the log.
5. After the build is done, check the artifacts on the build page.

For PipelineB, I check that `doc.tar.gz` is created (around 93 MiB).
I also extract it and open `html/index.html` in a browser to make sure
doxygen worked correctly.

For PipelineC, I check 3 things:

- `doxygen-warnings.log` is not empty. This is important because
  doxygen does not fail even if `WARN_LOGFILE` is wrong, so I have
  to look at the file directly.
- `warnings.csv` starts with `Line,File,Message`.
- The CSV has fewer rows than the log file. This means the parser is
  filtering noise correctly, not just copying the log.

I also run each pipeline 2 times to make sure it works the same way
every time. The pipeline does `rm -rf` at the start, so old files do
not affect the new build.

## How I tested the python parser (RepoC)

The parser uses only Python standard library. I wrote unit tests with
`pytest`. The test file is in `tests/test_parser.py`.

The tests check:

- The regex matches a normal warning line.
- The regex matches an error line (not just warning).
- The regex does not match noise (empty line, general message, banner).
- `parse_log` reads a file and returns only valid rows.
- `write_csv` writes the correct header and rows.

To run the tests:

```bash
cd RepoC
pip install -r requirements-dev.txt
pytest
```

After unit tests, I also test the parser with the real warning log
from PipelineC and check the CSV in a spreadsheet to make sure the
columns are correct.

## What is the advantage of LFS?

`doc.tar.gz` is around 93 MiB. If we commit this file directly in git,
every clone has to download every old version of the file. After many
builds, the repo size becomes very big.

Git LFS (Large File Storage) replaces the binary file in git with a
small text pointer (just a hash and size). The real file is stored on
a separate LFS server. When you clone, you only download the pointers.
The real files are downloaded only when you need them.

GitHub also counts LFS storage separately from the normal repo storage.

Reference: https://git-lfs.com/

## How to enable LFS for this repo

The git way:

```bash
git lfs install
git lfs track "*.tar.gz"
git add .gitattributes
git commit -m "track tar.gz with LFS"
git push
```

If the binary files are already in git history, you also need to
migrate them:

```bash
git lfs migrate import --include="*.tar.gz"
```

This rewrites git history. Be careful if other people share the repo.

References:

- https://git-lfs.com/
- https://docs.github.com/en/repositories/working-with-files/managing-large-files

## Easier alternatives

For build artifacts, I think there are easier ways than LFS:

1. **Do not commit the artifact at all.** Jenkins already saves
   artifacts per build with retention policy. We can download from the
   build page when we need the file.

2. **GitHub Releases.** If we want to attach the file to a tag, we can
   use Releases. Release files are stored separately from the repo.

3. **Object storage like AWS S3 or Google Cloud Storage.** This is
   cheaper than LFS for big files and works with any git host.

LFS is good when the binary really belongs in the repo, like logos or
test fixtures. For build outputs, "store somewhere else and link to it"
is usually better.
