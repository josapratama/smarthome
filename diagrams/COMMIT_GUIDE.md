# Git Commit Guide for Diagrams

## 📦 Files Created

Total: 15 files

### Diagram Files (12)

1. `erd.puml` - Entity Relationship Diagram
2. `class-diagram.puml` - Class Diagram
3. `usecase.puml` - Use Case Diagram
4. `architecture.puml` - System Architecture (C4)
5. `deployment.puml` - Deployment Diagram
6. `state-device.puml` - Device State Machine
7. `sequence-login.puml` - Login Sequence
8. `sequence-device-control.puml` - Device Control Sequence
9. `sequence-automation.puml` - Automation Trigger Sequence
10. `activity-device-pairing.puml` - Device Pairing Activity
11. `activity-automation-execution.puml` - Automation Execution Activity

### Documentation Files (4)

12. `README.md` - Main documentation
13. `SUMMARY.md` - Quick summary
14. `index.html` - Web viewer
15. `.gitignore` - Git ignore rules

## 🚀 How to Commit

### Option 1: Single Commit (Recommended)

```bash
cd smarthome
git add diagrams/
git commit -m "docs: add comprehensive UML diagrams for smart home system

- Add ERD with 15+ entities and relationships
- Add class diagram with 30+ classes and 8 packages
- Add use case diagram with 80+ use cases and 5 actors
- Add system architecture (C4 container diagram)
- Add deployment diagram with Docker infrastructure
- Add device state machine diagram
- Add 3 sequence diagrams (login, device control, automation)
- Add 2 activity diagrams (device pairing, automation execution)
- Add comprehensive documentation (README, SUMMARY, index.html)
- Add .gitignore for PlantUML output files

Total: 12 diagram files + 3 documentation files"
```

### Option 2: Multiple Commits (Detailed)

```bash
cd smarthome

# Commit structural diagrams
git add diagrams/erd.puml diagrams/class-diagram.puml
git commit -m "docs(diagrams): add ERD and class diagram"

# Commit behavioral diagrams
git add diagrams/usecase.puml diagrams/state-device.puml
git add diagrams/activity-*.puml
git commit -m "docs(diagrams): add use case, state, and activity diagrams"

# Commit interaction diagrams
git add diagrams/sequence-*.puml
git commit -m "docs(diagrams): add sequence diagrams for key flows"

# Commit deployment diagrams
git add diagrams/architecture.puml diagrams/deployment.puml
git commit -m "docs(diagrams): add architecture and deployment diagrams"

# Commit documentation
git add diagrams/README.md diagrams/SUMMARY.md diagrams/index.html diagrams/.gitignore
git commit -m "docs(diagrams): add documentation and web viewer"
```

## 📋 Commit Message Convention

Follow conventional commits format:

```
docs(diagrams): <description>

[optional body]

[optional footer]
```

### Examples

```bash
# Simple
git commit -m "docs(diagrams): add UML diagrams"

# Detailed
git commit -m "docs(diagrams): add comprehensive UML diagrams

- Add structural diagrams (ERD, class, architecture)
- Add behavioral diagrams (use case, state, activity)
- Add interaction diagrams (sequence)
- Add deployment diagrams
- Add documentation and web viewer"

# With breaking change
git commit -m "docs(diagrams): restructure diagram organization

BREAKING CHANGE: moved all diagrams to diagrams/ folder"
```

## ✅ Pre-Commit Checklist

Before committing, verify:

- [ ] All `.puml` files render correctly (test with Alt+D in VS Code)
- [ ] No syntax errors in PlantUML code
- [ ] README.md is complete and accurate
- [ ] index.html opens correctly in browser
- [ ] .gitignore includes all necessary patterns
- [ ] File names follow kebab-case convention
- [ ] All diagrams are referenced in documentation

## 🔍 Verify Before Push

```bash
# Check what will be committed
git status

# Review changes
git diff --cached

# Check commit message
git log -1

# If everything looks good
git push origin <branch-name>
```

## 📝 Post-Commit Tasks

After committing:

1. **Update Project README**
   - Add link to diagrams folder
   - Mention diagram documentation

2. **Generate Images** (optional)

   ```bash
   cd diagrams
   plantuml *.puml -o exports/
   ```

3. **Update Wiki/Confluence** (if applicable)
   - Upload generated images
   - Link to GitHub diagrams

4. **Notify Team**
   - Share in team chat
   - Mention in standup/meeting

## 🎯 Best Practices

1. **Commit diagrams with related code changes**
   - If you update database schema, update ERD in same commit
   - If you add new feature, update use case diagram

2. **Keep commits atomic**
   - One logical change per commit
   - Don't mix diagram updates with code changes

3. **Write descriptive messages**
   - Explain what diagrams were added/updated
   - Mention why if not obvious

4. **Review before committing**
   - Test all diagrams render correctly
   - Check for typos in documentation

## 🔄 Update Workflow

When updating existing diagrams:

```bash
# 1. Make changes to diagram file
# 2. Test rendering
# 3. Update documentation if needed
# 4. Commit with clear message

git add diagrams/erd.puml diagrams/README.md
git commit -m "docs(diagrams): update ERD to include new UserPreference table"
```

## 📊 Diagram Maintenance

Regular maintenance tasks:

- **Weekly:** Review diagrams for accuracy
- **Monthly:** Update outdated diagrams
- **Per Sprint:** Add diagrams for new features
- **Per Release:** Generate and archive diagram exports

---

**Ready to commit?** Use Option 1 (Single Commit) for simplicity!
