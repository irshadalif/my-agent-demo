# Contributing Guidelines

Thank you for considering contributing to this project! By participating in this project, you agree to abide by the following guidelines.

## How to Contribute

1. **Fork the repository** – Click the "Fork" button at the top of the repository page.
2. **Clone your fork** –
   ```bash
   git clone https://github.com/your-username/my-agent-demo.git
   cd my-agent-demo
   ```
3. **Create a new branch** – Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make your changes** – Follow the existing code style and add tests where appropriate.
5. **Commit your changes** – Write clear and concise commit messages.
   ```bash
   git add .
   git commit -m "Add brief description of the change"
   ```
6. **Push to your fork** –
   ```bash
   git push origin feature/your-feature-name
   ```
7. **Open a Pull Request** – Go to the original repository and open a PR against the `main` branch. Include a clear description of what your PR does and any relevant issue numbers.

## Code Style

- Use **PEP 8** style guidelines for Python code.
- Keep line length to a maximum of **88 characters**.
- Run `flake8` and `black` locally before submitting a PR.

## Testing

- Add unit tests for new functionality.
- Ensure all existing tests pass by running:
  ```bash
  pytest
  ```

## Issue Reporting

- Search existing issues before opening a new one.
- Provide a clear title and description, including steps to reproduce any bugs.

## Pull Request Review Process

- One of the maintainers will review your PR.
- Be responsive to feedback and make any requested changes.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

Thank you for your contributions!