We want to enforce [conventional commits](https://www.conventionalcommits.org/en/v1.0.0-beta.3/#summary) so that our [changelog](https://github.com/NREL/OpenStudio-BuildStock/blob/master/CHANGELOG.md) may be updated automatically using [conventional-changelog](https://github.com/conventional-changelog/standard-version). This will also contribute to a more structured and informative commit history.

The commit message should be structured as follows:
```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

List of possible commit types and scope:
* `<ci>`: Changes to our CI configuration files and scripts
* `<docs>`: Documentation only changes
  - (readme)
  - (read_the_docs)
  - (visualizations)
* `<feat>`: A new feature
  - (measures)
  - (projects)
  - (resources)
* `<fix>`: A bug fix
  - (measures)
  - (projects)
  - (resources)
* `<perf>`: A code change that improves performance
* `<refactor>`: A code change that neither fixes a bug nor adds a feature
  - (measures)
  - (projects)
  - (resources)
* `<style>`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* `<test>`: Adding missing tests or correcting existing tests

If the commit conforms to more than one commit type, then you should be making multiple commits.

Examples of commit messages:

TBD