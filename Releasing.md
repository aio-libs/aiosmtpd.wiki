## Preparation

* Prepare GPG signing key
  * Update `README.rst` and `DESCRIPTION.rst` if you're creating new keys
* Install `twine`
* Setup the `.pypirc` file (configuration for twine)
* Test that signing with twine works (try uploading to test-pypi)

## General Steps

1. Make sure all PRs for the release have been merged

2. Make sure the "aiosmtpd CI" GitHub Action completes successfully

3. Do the following **on local:**

   * Bump Version and Commit; do NOT push
   * Fix `NEWS.rst` and Commit; do NOT push

4. Run `release.py`

5. Verify that latest doc build on ReadTheDocs is successful
