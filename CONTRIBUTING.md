# Contributing to Exam Question Pattern Analyzer

First off, thank you for considering contributing to the Exam Question Pattern Analyzer! It's people like you that make this project better for everyone.

## 🌟 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples**
- **Describe the behavior you observed and what you expected**
- **Include screenshots if applicable**
- **Mention your browser and operating system**

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description of the proposed feature**
- **Explain why this enhancement would be useful**
- **List any similar features in other tools (if applicable)**

### Pull Requests

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Make your changes
4. Test your changes thoroughly
5. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
6. Push to the branch (`git push origin feature/AmazingFeature`)
7. Open a Pull Request

## 📝 Coding Standards

### HTML
- Use semantic HTML5 elements
- Maintain proper indentation (2 or 4 spaces)
- Add comments for complex sections
- Ensure accessibility (ARIA labels, alt text)

### CSS
- Use meaningful class names
- Follow BEM naming convention when possible
- Group related properties together
- Add comments for complex styles

### JavaScript
- Use ES6+ features
- Write clear, self-documenting code
- Add JSDoc comments for functions
- Use meaningful variable names
- Handle errors gracefully
- Keep functions small and focused

### Example:
```javascript
/**
 * Analyzes question paper text and extracts key topics
 * @param {string} text - The question paper text
 * @param {number} topN - Number of top topics to return
 * @returns {Array} Array of topics with frequencies
 */
function extractTopics(text, topN = 10) {
    // Implementation
}
```

## 🧪 Testing

- Test your changes in multiple browsers (Chrome, Firefox, Safari, Edge)
- Test on different screen sizes (mobile, tablet, desktop)
- Verify that existing functionality still works
- Check console for errors

## 📖 Documentation

- Update README.md if you change functionality
- Add comments to complex code
- Update inline documentation
- Create examples for new features

## 🎯 Development Workflow

1. **Check existing issues** - See if your idea/bug is already being discussed
2. **Create an issue** - Describe what you plan to work on
3. **Fork and clone** - Get a local copy of the project
4. **Create a branch** - Name it descriptively (e.g., `fix-chart-rendering`)
5. **Make changes** - Write clean, tested code
6. **Commit** - Use clear commit messages
7. **Push** - Upload your changes to your fork
8. **Pull Request** - Submit for review

## 💬 Commit Message Guidelines

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests after the first line

### Examples:
```
Add year-wise trend analysis chart

Implement line chart visualization for tracking
topic frequency changes across multiple years.
Resolves #123
```

## 🏆 Recognition

Contributors will be recognized in:
- README.md contributors section
- Project documentation
- Release notes

## 📋 Issue Labels

- `bug` - Something isn't working
- `enhancement` - New feature or request
- `documentation` - Improvements to documentation
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention needed
- `question` - Further information requested

## 🤔 Questions?

Feel free to:
- Open an issue with the `question` label
- Contact the maintainers directly
- Check the project wiki

## 📜 Code of Conduct

### Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

### Our Standards

**Positive behavior includes:**
- Being respectful of differing viewpoints
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards others

**Unacceptable behavior includes:**
- Trolling, insulting/derogatory comments
- Public or private harassment
- Publishing others' private information
- Other unprofessional conduct

Thank you for contributing! 🎉
