# 🤝 Collaboration Guide

This document outlines the workflow, conventions, and best practices for contributing to **UE5-AccessibleAudio**.

---

## 🌿 Branch Naming Conventions

Use descriptive branch names with prefixes:

| Prefix | Purpose | Example |
|--------|---------|---------|
| \eature/\ | New features or enhancements | \eature/spatial-audio-system\ |
| \ix/\ | Bug fixes | \ix/audio-clipping-issue\ |
| \hotfix/\ | Critical production fixes | \hotfix/crash-on-startup\ |
| \efactor/\ | Code refactoring (no feature changes) | \efactor/audio-manager-cleanup\ |
| \docs/\ | Documentation updates | \docs/update-readme\ |
| \	est/\ | Test additions or modifications | \	est/add-audio-unit-tests\ |
| \elease/\ | Release preparation | \elease/v1.0.0\ |

### Examples:
\\\ash
git checkout -b feature/haptic-feedback-integration
git checkout -b fix/tts-memory-leak
git checkout -b docs/api-reference-update
\\\

---

## 💬 Commit Message Format

Follow the **Conventional Commits** standard for clear history:

\\\
<type>(<scope>): <short description>

[optional body]

[optional footer]
\\\

### Types:
- \eat\: New feature
- \ix\: Bug fix
- \docs\: Documentation changes
- \style\: Code style (formatting, whitespace)
- \efactor\: Code restructuring
- \	est\: Adding or updating tests
- \chore\: Maintenance tasks

### Examples:
\\\ash
git commit -m "feat(audio): add spatial audio navigation system"
git commit -m "fix(plugin): resolve memory leak in TTS module"
git commit -m "docs(readme): update installation instructions"
git commit -m "refactor(subsystem): simplify audio manager initialization"
\\\

### Multi-line commit:
\\\ash
git commit -m "feat(haptics): integrate haptic feedback with audio cues

- Added HapticAudioCorrelator class
- Implemented synchronization between audio events and haptic patterns
- Added Blueprint nodes for designer use

Closes #42"
\\\

---

## 🔄 Pull Request Workflow

### 1. Before Creating a PR

- [ ] Pull latest changes from \main\: \git pull origin main\
- [ ] Ensure your branch is up to date: \git rebase main\
- [ ] Test your changes locally
- [ ] Run Unreal Engine and verify no errors
- [ ] Update documentation if needed

### 2. Creating the PR

- Use a clear, descriptive title
- Reference related issues (e.g., "Fixes #123")
- Fill out the PR template completely
- Add screenshots/videos for visual changes
- Request reviews from relevant maintainers

### 3. PR Title Format

\\\
[Type] Brief description of changes
\\\

**Examples:**
- \[Feature] Add voice command system\
- \[Fix] Resolve audio stuttering on low-end hardware\
- \[Docs] Update plugin usage examples\

### 4. Review Process

- Address reviewer feedback promptly
- Push additional commits to the same branch
- Mark conversations as resolved once addressed
- Ensure CI/CD checks pass (when implemented)

### 5. Merging

- **Squash and merge** for feature branches (clean history)
- **Rebase and merge** for hotfixes (preserve individual commits)
- Delete branch after merging

---

## 🧪 Testing Guidelines

Before submitting:

1. **Compile the project** in Development and Shipping configurations
2. **Test in-editor** functionality
3. **Package the project** to ensure no packaging errors
4. **Test on target platforms** (Windows primarily)
5. **Run existing tests** (if applicable)

---

## 📦 Git LFS Best Practices

- **Don't commit large files without LFS**: Check \.gitattributes\ is configured
- **Verify LFS tracking**: \git lfs ls-files\
- **Pull LFS files after clone**: \git lfs pull\

---

## 🚫 What NOT to Commit

- \Binaries/\ and \Intermediate/\ folders
- \.sln\ and \.vs/\ files (generated files)
- \Saved/\ folder (logs, configs, screenshots)
- Personal IDE settings (\.idea/\, \.vscode/\ unless shared configs)
- Large files not tracked by LFS

---

## 🏷️ Release Versioning

Follow **Semantic Versioning** (SemVer):

\\\
MAJOR.MINOR.PATCH
\\\

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

**Example**: \1.2.3\

---

## 🆘 Getting Help

- **Check existing issues** before creating new ones
- **Ask in discussions** for questions
- **Tag maintainers** for urgent issues

---

## ✅ PR Checklist

Before submitting, ensure:

- [ ] Code compiles without errors
- [ ] No Unreal Engine warnings introduced
- [ ] Code follows project style (match existing code)
- [ ] Documentation updated (if public API changed)
- [ ] Commit messages follow convention
- [ ] Branch is up to date with \main\
- [ ] PR description is clear and complete

---

**Thank you for contributing to accessible gaming! 🎮♿**
