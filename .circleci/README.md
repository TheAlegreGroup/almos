# Publishing ALMOS to PyPI

The existing GitHub OAuth pipeline runs the tests and coverage on pushes,
including pushes to `master`. Scheduled runs also execute the tests and
coverage. Publication requires a push to `master`.

GitHub Actions runs `check-pr-version` on pull requests targeting `master`. It
compares `ALMOS_VERSION` in the proposed merge with the version on `master`
used to create that merge. Set a strictly higher public PEP 440 version in
`almos/package_versions.py` before merging.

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

4. After the first run reports `check-pr-version`, edit the active `master`
   ruleset in GitHub **Settings → Rules → Rulesets**. Under **Require status
   checks to pass**, add `check-pr-version` with **GitHub Actions** as the
   expected source. Enable **Require branches to be up to date before merging**
   so a second PR with the same version cannot merge after another PR advances
   `master`. Remove bypass entries from that ruleset if the check must apply to
   administrators as well.
