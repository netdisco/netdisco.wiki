## From your computer

Releasing Netdisco requires adding a tag. Before that, please do the following:

* Update the Changes file
  * Run `git log --oneline`
  * Ensure each item features in the Changes file
  * Categories are subjective (`NEW FEATURES`, `ENHANCEMENTS`, `BUG FIXES`)
  * Put the issue/PR numnber at the start of the line
  * Sort lines in each category to have ascending issue/PR numbers
  * Use today's date for the new section
  * Semantic versioning:
    * MAJOR version is always 2
    * MINOR version gets incremented:
      * when `NEW FEATURES` are added, or
      * some breaking change, or
      * action required by the user
    * otherwise increment the PATCH number
* Edit `lib/App/Netdisco.pm` and edit the `VERSION` number at the top
* Edit Build.PL if you added/changed any Perl dependencies
* Run the following:
```
perl ./Build.PL
rm MANIFEST && ./Build manifest
./Build distmeta
./Build distclean
```
* Run `git diff` and visually check and confirm all changes are as expected
* Run (substituting the version!):
```
git commit -a -m 'release 2.XXXXXX'
git tag -a -m 'version 2.XXXXXX' 2.XXXXXX
git push
```

The build and release will take about 1 hour 30 minutes, and can be monitored here: https://github.com/netdisco/netdisco/actions/workflows/test_and_publish.yml

Note that Netdisco will be released to CPAN even if the container build fails (issue in the workflow ordering), so keep an eye on that.

Bonus step: for extra brownie points, update the Configuration Guide if any config settings have been added or changed: https://github.com/netdisco/netdisco/wiki/Configuration

## From GitHub Codespaces

1. Start a codespace in the main netdisco repo
1. Run `curl -sL -o /tmp/cpanm https://cpanmin.us/ && chmod +x /tmp/cpanm`
1. Run:
```
/tmp/cpanm --notest --verbose --local-lib=~/perl5 DBIx::ClassFile::Spec Module::Build Alien::ultraviolet ExtUtils::Config ExtUtils::Helpers ExtUtils::InstallPaths File::ShareDir Path::Class IO::Pty local::lib App::local::lib::helper
```
1. Then follow the regular process above, editing `Changes` and running:
```
~/perl5/bin/localenv perl ./Build.PL
# followed by...
~/perl5/bin/localenv ./Build ....
```
1. NB you might also need `git push --tags` as well as `git push`