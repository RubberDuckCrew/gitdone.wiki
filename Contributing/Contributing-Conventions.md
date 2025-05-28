To maintain a consistent and organized codebase, we have established the following conventions for contributing to our project. Please adhere to these guidelines when making contributions.

## Commit Messages

We use the [GitMoji](https://gitmoji.dev/) convention for commit messages. This helps us maintain clarity and consistency in our commit history. Here are some examples of commit messages:

-   `🐛 Fix error while user image is loading`
-   `✨ Add editing todos`
-   `📝 Update README with new installation instructions`

## Branch Naming

When creating branches for your contributions, please use one of the following prefixes to indicate the type of work being done. This helps in categorizing and understanding the purpose of each branch at a glance.

| Prefix      | Gitmoji | Description                                            | Example                       | Labels             |
| ----------- | ------- | ------------------------------------------------------ | ----------------------------- | ------------------ |
| `feature/`  | ✨      | Implementing a new feature or major functionality      | `feature/user-authentication` | ✨ Enhancement     |
| `fix/`      | 🐛      | Fixing a bug, issue, or regression                     | `fix/crash-on-startup`        | 🐛 Bug, 🚑️ Hotfix |
| `docs/`     | 📝      | Documentation updates or improvements                  | `docs/api-usage-guide`        | 📝 Documentation   |
| `test/`     | 🧪      | Adding or updating tests (unit, integration, etc.)     | `test/user-service-tests`     | 🧪 Testing         |
| `refactor/` | ♻️      | Code refactoring without changing existing behavior    | `refactor/database-layer`     | ♻️ Refactor        |
| `ui/`       | 💄      | User interface or experience improvements              | `ui/button-alignment`         | 💄 UI/UX           |
| `ci/`       | 👷      | CI/CD or automation pipeline changes                   | `ci/update-pipeline`          | 👷 CI/CD           |
| `config/`   | 🔧      | Configuration file changes or updates                  | `config/update-env-variables` | 🔧 Configuration   |
| `security/` | 🔒️     | Fixing or improving security-related functionality     | `security/fix-token-leak`     | 🔒️ Security       |
| `chore/`    | 🛠️      | General maintenance, dependency updates, tooling, etc. | `chore/improve-logging`       | 🛠️ Maintenance     |

## Labels

When creating pull requests and issues , please use the appropriate labels to categorize your changes. This helps maintainers quickly understand the nature of your contribution. The labels should match the prefixes used in branch naming.

| Label               | Description                                                           | Color                                         | Branch Prefix |
| ------------------- | --------------------------------------------------------------------- | --------------------------------------------- | ------------- |
| ✨ Enhancement      | New feature or request                                                | <span style="color: #eeff00;">■</span> eeff00 | `feature/`    |
| 🐛 Bug              | Something isn't working as intended                                   | <span style="color: #ff4545;">■</span> ff4545 | `fix/`        |
| ⚠️ Mistake          | Mistake that doesn't influence usability                              | <span style="color: #ff4545;">■</span> ff4545 | `fix/`        |
| 🚑️ Hotfix          | Critical or emergency fix                                             | <span style="color: #b60205;">■</span> b60205 | `fix/`        |
| 🔒️ Security        | Address security vulnerabilities                                      | <span style="color: #b60205;">■</span> b60205 | `security/`   |
| 📌 Dependencies     | External library or package updates                                   | <span style="color: #4da0ff;">■</span> 4da0ff | `chore/`      |
| 📝 Documentation    | Improvements or additions to documentation                            | <span style="color: #005999;">■</span> 005999 | `docs/`       |
| ♻️ Refactor         | Code improvements without changing function                           | <span style="color: #009600;">■</span> 009600 | `refactor/`   |
| 🧪 Testing          | Add or improve tests                                                  | <span style="color: #00ff15;">■</span> 00ff15 | `test/`       |
| 💄 UI/UX            | Changes related to the user interface and experience                  | <span style="color: #ff2590;">■</span> ff2590 | `ui/`         |
| 👷 CI/CD            | Changes related to continuous integration/deployment                  | <span style="color: #00fff0;">■</span> 00fff0 | `ci/`         |
| 🔧 Configuration    | Changes to configuration files or settings                            | <span style="color: #868686;">■</span> 868686 | `config/`     |
| 🛠️ Maintenance      | General maintenance and updates                                       | <span style="color: #545454;">■</span> 545454 | `chore/`      |
| ⚗️ Request Build    | Requests a build                                                      | <span style="color: #00ff9d;">■</span> 00ff9d | -             |
| 🧐 Size Analysis    | Request for size analysis of the APK (only alongside a build request) | <span style="color: #00a164;">■</span> 00a164 | -             |
| 💬 Discussion       | Open discussion or brainstorming                                      | <span style="color: #6f22ff;">■</span> 6f22ff | -             |
| ❓ Question         | Further information is requested                                      | <span style="color: #a16eff;">■</span> a16eff | -             |
| ❌ Wontfix          | This will not be worked on                                            | <span style="color: #ffffff;">■</span> ffffff | -             |
| 🔄 Duplicate        | This issue or pull request already exists                             | <span style="color: #bbbbbb;">■</span> bbbbbb | -             |
| 🚧 Work in Progress | This is not yet complete                                              | <span style="color: #ffa500;">■</span> ffa500 | -             |

> Note: The labels without a branch prefix are used for issues and pull requests that do not correspond to a specific branch type, such as discussions or questions.
