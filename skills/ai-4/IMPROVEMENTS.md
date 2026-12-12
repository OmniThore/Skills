# AI-4 Skill Improvements

*Enhancements made to specialize the coding assistant for Golang, PHP, Docker, and configuration file formatting.*

---

## 🎯 Summary of Changes

This improvement transforms the AI-4 skill from a **generic coding assistant** into a **specialized expert** for:

1. **Golang** - Following Uber style guide, Effective Go, and community best practices
2. **PHP** - PSR-12 compliant with modern PHP (8.0+) and static analysis
3. **Docker** - Expert docker-compose.yaml formatting and Docker best practices
4. **Configuration Files** - YAML formatting, validation, and organization

All recommendations are **research-backed** from credible sources:
- GitHub repositories (Uber, PHP-FIG, Docker, etc.)
- Official language documentation
- Community best practice guides

---

## 📋 What's New

### 1. Language-Specific Expertise

#### Golang Enhancements
- **Style Guide**: Uber Go Style Guide integration with specific rules
- **Code Patterns**: Struct design, interface design, channel usage patterns
- **Error Handling**: Custom error types, wrapping, proper handling
- **Tooling**: golangci-lint configuration, recommended linters
- **Testing**: Table-driven tests, HTTP handler tests, mocking
- **Project Structure**: Recommended Go project layout

#### PHP Enhancements
- **PSR-12 Compliance**: Detailed PSR-12 rules and examples
- **Modern PHP**: PHP 8.0+ features and patterns
- **Static Analysis**: PHPStan, Psalm, PHPCS, PHPMD integration
- **Framework Patterns**: Symfony, Doctrine, API Platform examples
- **Testing**: PHPUnit, integration tests, test patterns
- **Project Structure**: Domain-driven design structure

#### Docker Enhancements
- **docker-compose.yaml**: Complete formatting and organization guide
- **Best Practices**: Production vs. development patterns
- **Security**: Non-root users, read-only filesystems, capability dropping
- **Validation**: docker-compose-linter, compose_format tools
- **Multi-file Config**: Extending and overriding configurations

### 2. New Support Files

#### docker-compose-examples.md
- 100+ practical examples for docker-compose.yaml
- Common service patterns (PostgreSQL, MySQL, Redis, etc.)
- Development and production configurations
- Networking, volumes, environment variables
- Health checks and security hardening
- Validation and formatting commands

#### language-examples.md
- Complete project structures for Go and PHP
- Code patterns and anti-patterns
- Error handling examples
- Testing examples (unit, integration)
- Configuration management
- HTTP service implementations
- Database access patterns

### 3. Improved SKILL.md

#### Enhanced Description
- Clear specialization statement
- Primary languages and focus areas
- Configuration expertise highlighted

#### Language-Specific Sections
- **Golang**: Uber style guide, tooling chain, recommended configuration
- **PHP**: PSR-12 rules, static analysis tools, modern practices
- **Docker**: File structure, YAML formatting, service organization

#### Practical Guidance
- Field order priority for docker-compose.yaml
- Service configuration templates
- Production checklists
- Anti-pattern warnings

#### Credible Sources
- Direct links to GitHub repositories
- Official documentation references
- Community best practice guides

---

## 🎯 Key Features

### For Golang Development
✅ **Code Style**: Follows Uber Go Style Guide strictly
✅ **Error Handling**: Custom error types with wrapping support
✅ **Testing**: Table-driven tests, proper mocking
✅ **Tooling**: golangci-lint with recommended linters
✅ **Project Structure**: Clean, idiomatic Go layout
✅ **Performance**: String conversion, capacity pre-allocation

### For PHP Development
✅ **PSR-12 Compliance**: All PSR-12 rules implemented
✅ **Modern PHP**: Type declarations, named arguments, attributes
✅ **Static Analysis**: PHPStan level 5+, Psalm integration
✅ **Framework Integration**: Symfony, Doctrine patterns
✅ **Testing**: PHPUnit, integration tests, test coverage
✅ **Project Structure**: Domain-driven design

### For Docker & docker-compose.yaml
✅ **Formatting**: YAML best practices, indentation, quoting
✅ **Organization**: Logical service ordering, field priority
✅ **Production Ready**: Health checks, resource limits, security
✅ **Validation**: docker-compose-linter, compose_format
✅ **Multi-file**: Base + environment-specific configurations
✅ **Examples**: 100+ real-world patterns and configurations

---

## 📊 Quality Improvements

### Before vs. After

| Aspect | Before | After |
|--------|--------|-------|
| **Specialization** | Generic coding assistant | Golang/PHP/Docker expert |
| **Configuration Files** | Generic mention | Detailed docker-compose.yaml guide |
| **Language Standards** | Generic (PSR, PEP 8) | Specific (PSR-12, Uber Go) |
| **Tooling** | Generic suggestions | Specific linters, analyzers |
| **Examples** | Limited | 200+ practical examples |
| **Sources** | Generic references | Credible GitHub/official docs |
| **Validation** | Not mentioned | docker-compose-linter, etc. |
| **Security** | Basic mention | Detailed hardening guide |

### Research-Backed
All recommendations are sourced from:
- **GitHub**: Uber-go/guide, php-fig/fig-standards, docker/compose
- **Official Docs**: go.dev, php.net, docs.docker.com
- **Community**: Haufe-Lexware/docker-style-guide, funkwerk/compose_format

---

## 🚀 How to Use

### For Docker Compose Formatting
```
User: "Format this docker-compose.yaml file"
AI-4: Provides properly formatted YAML with:
  - Correct indentation (2 spaces)
  - Logical service ordering
  - Standardized field ordering
  - Preserved comments
  - Document markers (--- and ...)
  - Best practice recommendations
```

### For Golang Code
```
User: "Write a REST API in Go"
AI-4: Provides:
  - Uber-style Go code
  - Proper error handling
  - Table-driven tests
  - Gin/Fiber HTTP handlers
  - GORM database integration
  - Configuration management
  - Dockerfile for containerization
```

### For PHP Code
```
User: "Create a Symfony API"
AI-4: Provides:
  - PSR-12 compliant code
  - Symfony best practices
  - Doctrine ORM patterns
  - PHPStan-ready code
  - Proper dependency injection
  - RESTful controller patterns
```

---

## 📁 File Structure

```
ai-4/
├── SKILL.md                    # Main skill instructions (improved)
├── docker-compose-examples.md  # 100+ docker-compose.yaml examples
├── language-examples.md        # Go and PHP code examples
└── IMPROVEMENTS.md             # This file
```

---

## 🎓 What You'll Get

### When Asking for Code
- **Standards-compliant**: Follows language-specific best practices
- **Well-documented**: Clear comments and explanations
- **Testable**: Includes testing recommendations
- **Production-ready**: Security, error handling, validation
- **Maintainable**: Clean architecture, separation of concerns

### When Asking for Docker Compose
- **Properly formatted**: Correct YAML syntax and structure
- **Organized**: Logical service and field ordering
- **Validated**: Follows docker-compose best practices
- **Secure**: Non-root users, read-only where possible
- **Production-ready**: Health checks, resource limits

### When Asking for Architecture
- **Domain-driven**: Clean separation of concerns
- **Scalable**: Designed for growth
- **Testable**: Easy to test components
- **Maintainable**: Clear, consistent patterns
- **Documented**: With examples and explanations

---

## ✨ Benefits

1. **Consistency**: All outputs follow established best practices
2. **Quality**: Higher code quality with fewer bugs
3. **Maintainability**: Easier to read, test, and modify
4. **Security**: Built-in security best practices
5. **Performance**: Optimized code and configurations
6. **Credibility**: Research-backed from official sources
7. **Learning**: Helps users learn best practices

---

## 🔧 Tools & Integrations

### Recommended Tooling

#### Golang
- **Linter**: golangci-lint (with staticcheck, revive, gosec, etc.)
- **Formatter**: gofmt, goimports
- **Testing**: Built-in testing, testify, gomock
- **Static Analysis**: go vet, staticcheck

#### PHP
- **Static Analysis**: PHPStan (level 5+), Psalm
- **Coding Standard**: PHP CodeSniffer (PSR-12)
- **Mess Detection**: PHPMD
- **Testing**: PHPUnit, Pest
- **Formatter**: PHP-CS-Fixer

#### Docker
- **Linter**: docker-compose-linter
- **Formatter**: compose_format
- **Validation**: docker compose config
- **Security**: Trivy, Grype

---

## 📞 Support

For issues or questions about the AI-4 skill improvements:
- Check the examples in `docker-compose-examples.md` and `language-examples.md`
- Review the credible sources linked in `SKILL.md`
- Ask for clarification on specific patterns or practices

---

**Version**: 2.0  
**Last Updated**: August 2026  
**Maintainer**: Thore Fellermann (BugenBuben)
