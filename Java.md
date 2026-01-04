# IntelliJ IDEA Checklist for Upgrading Java 8 → Java 18

| Task | Substeps | Help URL |
|------|----------|----------|
| Set project SDK to Java 18 | - Open "File → Project Structure" <br> - Select "Project" tab <br> - Set "Project SDK" to Java 18 <br> - Set "Project language level" to 18 | https://www.jetbrains.com/help/idea/sdk.html |
| Enable inspections for deprecated APIs | - Go to "Settings → Editor → Inspections" <br> - Enable "Java → Deprecated API usage" <br> - Run "Code → Inspect Code" on project | https://www.jetbrains.com/help/idea/inspections-settings.html |
| Highlight new syntax features | - Ensure "Project language level" is set to 18 <br> - Write sample code using var, text blocks, records <br> - Verify IDE highlights errors if level mismatch | https://www.jetbrains.com/help/idea/configuring-language-level.html |
| Apply quick fixes and refactors | - Place cursor on warning <br> - Press "Alt+Enter" for quick fix <br> - Use "Refactor → Refactor This" for batch changes | https://www.jetbrains.com/help/idea/refactoring-source-code.html |
| Update build tools (Maven/Gradle) | - Open "pom.xml" or "build.gradle" <br> - Set "maven.compiler.source" / "target" or "java { toolchain { languageVersion = 18 } }" <br> - Sync project with IDE | https://www.jetbrains.com/help/idea/maven-support.html <br> https://www.jetbrains.com/help/idea/gradle.html |
| Run static analysis | - Use "Analyze → Inspect Code" <br> - Review warnings for illegal reflective access or outdated APIs <br> - Apply suggested fixes | https://www.jetbrains.com/help/idea/code-inspection.html |
| Migrate to modules (JPMS) if needed | - Create "module-info.java" in "src/main/java" <br> - Define "requires" and "exports" clauses <br> - Use IDE quick fixes for missing module declarations | https://www.jetbrains.com/help/idea/creating-modules.html |
| Upgrade testing support | - Add JUnit 5 dependency in Maven/Gradle <br> - Use IDE quick fix to replace "@Test" imports <br> - Run tests with IntelliJ's JUnit 5 runner | https://www.jetbrains.com/help/idea/testing.html |

---

## Useful URLs

- Keyboard shortcuts: https://www.jetbrains.com/help/idea/keyboard-shortcuts-you-cannot-miss.html  
- Community support URL: https://intellij-support.jetbrains.com/hc/en-us/community/topics  
- Maven author's personal blog (Jason van Zyl): https://jvanzyl.wordpress.com/  
- Gradle author's personal blog (Hans Dockter): https://hansdockter.com/  
- JUnit author's personal blog (Kent Beck): https://www.kentbeck.com/  
- IntelliJ Store URL: https://www.jetbrains.com/store/idea/
