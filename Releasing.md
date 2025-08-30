<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Get the latest sources:](#get-the-latest-sources)
- [Change version in version.py](#change-version-in-versionpy)
- [Update ChangeLog:](#update-changelog)
- [Update CHANGES.rst from ChangeLog](#update-changesrst-from-changelog)
- [Check the package from GitHub](#check-the-package-from-github)
- [Make packages, check, and tag](#make-packages-check-and-tag)
- [Release on GitHub](#release-on-github)
- [Get on PyPI](#get-on-pypi)
- [Push and Pull tags:](#push-and-pull-tags)
- [Move dist files to `uploaded`](#move-dist-files-to-uploaded)

<!-- markdown-toc end -->

# Get the latest sources:

    git pull

If we are tracking an API change, check `.github/workflows` to see if we can use PyPI packages instead of GitHub repositories.

# Change version in version.py

    $ emacs pymathics/version.py
    $ source pymathics/version.py
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .


# Update ChangeLog:

    $ make ChangeLog
    $ codespell ChangeLog

If ChangeLog has spelling typos, make the corrections and:

    $ cp ChangeLog ChangeLog-spell-corrected
    $ mv ChangeLog.orig ChangeLog
    $ make ChangeLog
    $ diff -u ChangeLog ChangeLog-spell-corrected

If the diff looks like it captures the corrections:

    $ diff -u ChangeLog ChangeLog-spell-corrected > ChangeLog-spell-corrected.diff


#  Update CHANGES.rst from ChangeLog

    $ emacs CHANGES.rst
    $ git commit --amend .
    $ git push   # get CI testing going early


# Check the package from GitHub

Todo: turn this into a script in `admin-tools`

	$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
	$ pyenv local 3.13.5  # or some other non-current version
	$ pip install -e git+https://github.com/Mathics3/Mathics3-Module-Base.git#egg=mathics3-module-base
	$ pip show mathics3-module-base
	$ pip uninstall mathics3-module-base
	$ popd

# Make packages, check, and tag

    $ make dist
    $ twine check dist/mathics3_module_base-$__version__*

# Release on GitHub

Goto https://github.com/Mathics3/Mathics3-Module-Base/releases/new

Set version, copy in `CHANGES.rst` item, upload binaries.

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

	$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest
	$ pushd /tmp/gittest
	$ pyenv local 3.13.5
	$ pip install -e git+https://github.com/Mathics3/Mathics3-Module-Base.git@$__version__#egg=mathics3-module-base
	$ pip uninstall mathics3_module_base
	$ popd

# Get on PyPI

	$ twine upload --verbose dist/mathics3_module_base-${__version__}*

Check on https://pypi.org/project/Mathics3-Module-Base/

# Push and Pull tags:

    $ git pull --tags

# Move dist files to `uploaded`

    $ mv -v dist/mathics3_module_base-${__version__}* dist/uploaded

Update `__version__` to `NEXT_VERSION.dev0`
