# Coding style guidelines:

**This project follows standard Java and Android coding style guidelines:**

1) [Android Code Guidelines](https://source.android.com/setup/contribute/code-style)
2) [Java Code Guidelines](https://google.github.io/styleguide/javaguide.html)

Coding style is tested using standard Google Checkstyle with small custom changes:
- Indentation is set to 4 spaces (instead of 2).
- Checkstyle allows 'else' statements to be placed both on a new line and after the curly bracket.

**Test coding style:**

1) cd PASPainTracker (project root directory)
2) chmod +x gradlew
3) ./gradlew checkstyle
4) ./gradlew lint