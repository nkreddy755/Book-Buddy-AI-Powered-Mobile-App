# Contributing to Book Buddy

First off, thank you for considering contributing to Book Buddy! It's people like you that make Book Buddy such a great tool.

## Code of Conduct

This project and everyone participating in it is governed by the Book Buddy Code of Conduct. By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the issue list as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

* **Use a clear and descriptive title**
* **Describe the exact steps which reproduce the problem**
* **Provide specific examples to demonstrate the steps**
* **Describe the behavior you observed after following the steps**
* **Explain which behavior you expected to see instead and why**
* **Include screenshots and animated GIFs if possible**
* **Include your environment details** (OS, Flutter version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

* **Use a clear and descriptive title**
* **Provide a step-by-step description of the suggested enhancement**
* **Provide specific examples to demonstrate the steps**
* **Describe the current behavior and expected behavior**
* **Explain why this enhancement would be useful**

### Pull Requests

* Fill in the required template
* Follow the Flutter/Dart styleguides
* Include appropriate test cases
* End all files with a newline
* Avoid platform-dependent code
* Document new code with comments
* Add/update documentation as needed

## Styleguides

### Git Commit Messages

* Use the present tense ("Add feature" not "Added feature")
* Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* Limit the first line to 72 characters or less
* Reference issues and pull requests liberally after the first line
* Consider starting the commit message with an applicable emoji:
    * 🎨 `:art:` when improving the format/structure of the code
    * 🐛 `:bug:` when fixing a bug
    * ✨ `:sparkles:` when introducing a new feature
    * 📚 `:books:` when writing docs
    * 🚀 `:rocket:` when improving performance
    * ✅ `:white_check_mark:` when adding tests
    * 🔧 `:wrench:` when fixing configuration files

### Dart/Flutter Styleguide

* Follow the [Effective Dart](https://dart.dev/guides/language/effective-dart) guide
* Use meaningful variable names
* Comment code that isn't immediately obvious
* Keep functions small and focused
* Use type annotations
* Format code using `dart format`
* Lint code using `dart analyze`

Example:
```dart
// Good
Future<void> fetchUserData(String userId) async {
  try {
    final userData = await api.getUser(userId);
    setState(() {
      _user = userData;
    });
  } catch (e) {
    print('Error fetching user: $e');
  }
}

// Avoid
void fetch(u) {
  // get data
  api.getUser(u).then((d) {
    this.user = d;
  });
}
```

## Development Setup

1. Fork and clone the repository
2. Create a new branch: `git checkout -b my-new-feature`
3. Make your changes
4. Test your changes: `flutter test`
5. Commit your changes: `git commit -am 'Add new feature'`
6. Push to the branch: `git push origin my-new-feature`
7. Submit a pull request

## Testing

Please write tests for new code. Run tests with:

```bash
flutter test
```

## Additional Notes

### Issue and Pull Request Labels

This section lists the labels we use to help organize and categorize issues and pull requests.

* `bug` - Something isn't working
* `enhancement` - New feature or request
* `documentation` - Improvements or additions to documentation
* `good first issue` - Good for newcomers
* `help wanted` - Extra attention is needed
* `question` - Further information is requested

## Recognition

Contributors will be recognized in:
* The README.md file
* Release notes
* The project's GitHub contributors page

Thank you for contributing! 🎉
