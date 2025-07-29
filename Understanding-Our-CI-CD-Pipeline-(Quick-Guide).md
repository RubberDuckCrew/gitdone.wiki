Our project uses a GitHub Actions pipeline to automatically test, build, and release our application. This ensures consistent code quality and smooth deployments.

## When Does It Run?
Every time you push something to a PR.

## What Does It Test?

The crucial first step is the test job, which validates your code:

1. Code Formatting (``dart format``): Checks if your Dart code follows our formatting standards. This is critical!

    **Fix it:** Run ``dart format .`` in your app/ directory to automatically format all files.

2. Code Analysis (``flutter analyze``): Scans for potential bugs, bad practices, and style issues.

3. Unit & Widget Tests (flutter test): Executes all our tests to ensure functionality works as expected.

> Your changes must pass the test job for the pipeline to continue. If it fails, check the logs, fix the issues (especially formatting!), and push again.

## Requesting a Build from a Pull Request

You can **manually trigger a build** for your Pull Request by adding the ``⚗️ Request Build`` label to it. Once the build is complete, the GitHub Action will automatically add a comment to your PR containing links to the generated build artifacts. **This can take a while.**

