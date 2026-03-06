## Release 0.3.0 (Mar 6, 2026)

	* Updated to support Hy 1.0+ (tested with Hy 1.2.0)
	* Fixed `hy.version` import for Hy 1.0+ compatibility
	* Updated macro completion to use `module._hy_macros` (Hy 1.0+ API)
	* Migrated packaging from setup.py to pyproject.toml
	* Removed Python 2 support and legacy imports
	* Removed stale jedhy git dependency from requirements (now optional)
	* Updated README with current install instructions

## Release 0.2.0 (Jul 13, 2023)

	* Added support for hy 0.24.0 + new fallback completer
	* Use hy.repr as the repr function
	* Added contents of env to completer result

## Release 0.1.1 (Aug 30, 2018)

	* completer fixes, thanks to Rainer Schuster (schuster-rainer@github)
		* fallback completer
		* relies on toolx and jedhy
	* on pypi now for easy pip install
	* new test notebook

## Release 0.1.0 (Aug 30, 2018)

	* Merge pull request #11 from toddrme2178/patch-1
		* Include LICENSE file in wheels

## Release 0.0.3 (Sep 6, 2017)

	* allow set/get_variable
	* Moved env init to allow set_variable
	* Update README.md
	* Merge pull request #3 from yuvallanger/patch-1
		* Add directions for a virtualenv installation
	* Updated notebook with Calysto things

## Release 0.0.2 (Sep 20, 2016)

	* add latex symbols

## Release 0.0.1 (Sep 20, 2016)

	* Monkeypatch sys.displayhook to catch return value
	* copy "Tutorial.ipynb" from hy_kernel
	* Initial version of a Jupyter Hy kernel based on MetaKernel
