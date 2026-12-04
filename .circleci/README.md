# Publishing ALMOS to PyPI

The existing GitHub OAuth pipeline runs the tests and coverage on pushes,
including pushes to `master`. Scheduled runs also execute the tests and
coverage. Publication requires a push to `master`.

When CircleCI receives a pull request event targeting `master`, `check-pr-version`
compares `ALMOS_VERSION` in `almos/package_versions.py` with the current version on
`master`. Any strictly higher public PEP 440 version passes, including a patch
release. The OAuth trigger sends push events, so the PR-specific check may be
absent on an OAuth-only project. Set the version you want to publish in the PR.

`publish-to-pypi` runs on pushes to `master` after `build-and-test` and
`codecov-coverage` succeed. It checks that `ALMOS_VERSION` is higher than every version
of `almos-kit` on PyPI, builds a source distribution and wheel, checks both with Twine,
and uploads them. An unavailable PyPI version check or a missing token fails the job.

## One-time setup

1. In CircleCI **Project Settings → Project Setup**, verify that the existing
   GitHub OAuth trigger includes pushes to `master`.
2. In PyPI **Account settings → API tokens**, create a token scoped to `almos-kit`.
3. In CircleCI **Organization Settings → Contexts**, create `almos-pypi-publish`,
   restrict it to the ALMOS project, and add the token as `ALMOS_PYPI_TOKEN`,
   including its `pypi-` prefix. Replace any previous expression requiring the
   GitHub App with the restriction below. It limits access to `master` pushes
   without SSH.

   ```text
   pipeline.git.branch == "master"
   and pipeline.event.name == "push"
   and not job.ssh.enabled
   ```

4. Configure `check-pr-version` as a required GitHub check only if the active
   integration reports it on pull requests to `master`.
