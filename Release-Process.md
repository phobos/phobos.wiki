The following is the process that must be followed before releasing a **beta** version of Phobos:

* "Bump version" commit which includes:
  * Update the CHANGELOG to have the new beta version at the top
  * Update `version.rb` to point to the new beta version
* `git push` (double check that everything is green)
* `rake build` and then `rake release`
* `git push --tags`

Before releasing a new **public** version of Phobos:

* Update an internal application to use the new beta version
* Deploy, verify
* Get comfortable
* Repeat steps above but with a non-beta version

Beta versions follow the next upcoming version - e.g. if the current version is 0.6.1, the next beta version would be 0.6.2-beta1, 0.6.2-beta2, etc., until we release 0.6.2.