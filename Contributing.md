# Contributing to Gitai 🤝

Thank you for your interest in contributing to **Gitai**!  
We’re excited to build a better AI-powered git experience together.

## Suggested contribution workflow

1.  **Fork the repo and create a topic branch**
2.  **Implement your feature or fix**
3.  **Add/adjust tests where appropriate**
4.  **Open a pull request describing the change and rationale**

If you'd like help designing an enhancement (hooks, CI integrations, new backends), open an issue first to discuss.

---

## Detailed Guide

### 1. Fork & Clone

```sh
git clone https://github.com/huseynovvusal/gitai.git
cd gitai
```

### 2. Set Up

- Make sure you have Go 1.24+ installed.
- Install dependencies:
  ```sh
  make deps
  ```

### 3. Create a Branch

```sh
git checkout -b feature/your-feature-name
```

### 4. Make Your Changes

- Follow Go best practices.
- Write clear commit messages (bonus points for using Gitai itself!).
- Add or update tests if needed.

### 5. Test Your Changes

```sh
make test
```

### 6. Lint Your Code

```sh
make lint
```

### 7. Push & Open a Pull Request

```sh
git push origin feature/your-feature-name
```

- Go to GitHub and open a PR.
- Describe your changes and reference any related issues.

---

## Code of Conduct

Be respectful, inclusive, and constructive.  
See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) if available.

---

## Need Help? 🆘

- Open an [issue](https://github.com/yourusername/gitai/issues) for bugs or feature requests.
- Join discussions or reach out via GitHub.

---

## Planned Features (Want to help?)

- **Conventional Commit Support:**  
  Help us add an option for Conventional Commits!
- **Branch Name Suggestions:**  
  Let’s make branch naming smarter.
- **Pre-commit Hook Integration:**  
  Automate commit message generation before every commit.

---

Happy coding! 🚀
