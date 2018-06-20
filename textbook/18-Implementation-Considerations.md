## 18.1 Coding Standards
- Docks API follow the [ESLint reccomended](https://eslint.org/docs/rules/) style guide
  along with the [Google ESLint style](https://github.com/google/eslint-config-google)
- Docks UI uses [TSLint](https://palantir.github.io/tslint/) for enforcing coding standards
- Each exposed function requires a JSDoc header documenting the function

### 18.1.3 Code Review Checklist
While the coding standards such as format, name and commenting conventions
are enforced using tools we also inspect code during code reviews.
The code review checklist depends on the role of the reviewer.
Code that does not pass the linting performed by the tools
automatically fail and cannot be included in the `develop` branch.

System Architect:
- Does the code implement the required functionality?
- Are there any security risks?
- Are there any architectural problems? Can a design pattern be applied?
- Will there be configuration problems when deploying?

Developer:
- Is the code readable?

## 18.6 Test Driven Development
Docks API follows the TDD process:
1. Interface for the module is written and returns default or null values
2. Tests are written according to the API specifications
3. Features are implemented and tested
4. Step 2 and 3 are repeated until all features are correctly implemented
5. Test coverage is checked using [Istanbuljs](https://github.com/istanbuljs/nyc)

## 18.7 Applying Agile Principles
- Each commit to the feature branch is unit and integration tested.
  This allows errors to be detected early and often
- Each Pull Request from feature to develop is also unit and integration tested.
  This allows code to be tested as if it has been merged, without actually being merged.
