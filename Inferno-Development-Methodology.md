# Code Promotion
To offer flexibility in development and maintain quality, working code on the `master` branch, Inferno uses the following code promotion practices:
* New Development
  * Development of the next release of Inferno occurs on the [`development` branch](https://github.com/siteadmin/inferno/tree/development)
  * Developers create new branches from the `development` branch to write any new code (bugfixes, feature enhancements, etc.) - no commits are made directly to the `development` branch
  * When bugfixes or new features are complete, the developer makes a pull request from their new branch to the `development` branch (*not* to `master`) and adds another project member as a reviewer
  * After a complete review, the assigned reviewer merges the new code into the `development` branch and deletes the branch created for the new code
* For scheduled releases, one of the Inferno devs will:
  * Run the unit tests to catch potential regression issues (`bundle exec rake`)
  * Increment the version number in [lib/version.rb](https://github.com/siteadmin/inferno/blob/master/lib/version.rb) according to [semantic versioning](https://semver.org/)
  * Test the [docker-based deployment to the ONC infrastructure](https://github.com/siteadmin/inferno-site-overlay)
  * Create a pull request for `development` into `master`, including the changelog for the release in the pull request description and assign another Inferno developer as a reviewer
  * The assigned reviewer runs the unit tests and performs a cursory run-through of the application front-end, then approves the pull request and **does not delete the `development` branch**

# External Contributions
TODO