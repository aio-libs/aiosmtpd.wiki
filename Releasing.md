## Preparation

* Prepare GPG signing key
  * Update `README.rst` and `DESCRIPTION.rst` if you're creating new keys
* Install `twine`
* Setup the `.pypirc` file (configuration for twine)
* Test that signing with twine works (try uploading to test-pypi)

## General Steps

1. Make sure all PRs for the release have been merged

2. Make sure the ["aiosmtpd CI" GitHub Action on "master"](https://github.com/aio-libs/aiosmtpd/actions?query=branch%3Amaster) has completed successfully

3. Do the following **on local:**

   * Bump Version and Commit; do NOT push
   * Fix `NEWS.rst` and Commit; do NOT push

4. Run `release.py`

   If you choose to NOT do "tag & push" during `release.py`, don't forget to follow up with a "tag & push"; the tag _must_ be an [_annotated tag_](https://git-scm.com/book/en/v2/Git-Basics-Tagging#_annotated_tags), and the push _must_ specify the `--tags` option.

5. Verify that latest doc build on ReadTheDocs is successful
