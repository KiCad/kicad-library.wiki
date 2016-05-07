# Frequently asked questions

### Why is my Pull Reqest not being merged?

You have to know, the library team is very busy, so merging patches could take some time. When there are outstanding issues ([KLC](https://github.com/KiCad/kicad-library/wiki/Kicad-Library-Convention)) left, fix them first.
When you think all is fine and no one has touched the Pull Request lately, don't hesitate to contact the library team using irc or the [mailing list](https://launchpad.net/~kicad-lib-committers).


### How can I speedup the review process?

The biggest hurdle why most Pull Requests are not accepted in their initial state are [KLC](https://github.com/KiCad/kicad-library/wiki/Kicad-Library-Convention) issues. Read the KLC clearfully and check it against your part.

You can also use the [kicad-library-utils](https://github.com/KiCad/kicad-library-utils) to do a basic check of the part. Most rules which are causing KLC problems are being tested with it.
Please note, some KLC rules have special cases, like different courtyard distances. Also, there are some exceptions why a specific KLC rule might be invalid in your case. Please point those out in the Pull Request so we can discuss them.

To simplify the review process, it would be nice to provide all required datasheet links in the Pull Request. Especially adding an image of your work would help to get fast response of your work, because we don't have to download the PR only to find out basic KLC issues are not meet.

Furthermore, please commit your changes to the master branch of your repository. This way, reviewers can test footprints simply by adding the URL in the fp-lib-table.