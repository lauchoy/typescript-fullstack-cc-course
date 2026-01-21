# Claude Code Course Framework - Implementation Guide

## Overview
This guide provides a complete blueprint for creating self-contained, command-driven courses that run entirely through Claude Code. Users clone the repo and start learning with a single command.

## Repository Structure

```
course-repo/
├── .clinerules                    # Core course behavior definitions
├── .course-state.json             # User progress tracking
├── .gitignore                     # Standard git exclusions
├── README.md                      # Course overview & setup
├── package.json                   # (Optional) Node dependencies
├── lessons/
│   ├── module-{N}/                # N = module number (1, 2, 3...)
│   │   ├── {N}-{L}-{slug}.md     # L = lesson number, slug = short identifier
│   │   ├── {N}-{L}-{slug}.md
│   │   └── quiz-{N}.md           # Module assessment
│   ├── module-{N+1}/
│   └── ...
├── exercises/                     # (Optional) Hands-on practice files
│   ├── module-{N}/
│   │   ├── exercise-{N}-{L}.js
│   │   └── solution-{N}-{L}.js
├── assets/                        # (Optional) Images, diagrams, resources
└── scripts/                       # (Optional) Automation helpers
    ├── init.js                    # First-run setup
    └── progress.js                # Progress calculation
```

## Naming Conventions

### Module Naming
- **Pattern**: `module-{N}` where N is zero-padded if >9 modules
- **Examples**: `module-1`, `module-2`, `module-10`
- **Purpose**: Alphabetical sorting maintains logical order

### Lesson Naming
- **Pattern**: `{MODULE}-{LESSON}-{slug}.md`
- **Components**:
  - `{MODULE}`: Module number (1, 2, 3...)
  - `{LESSON}`: Lesson number within module (1, 2, 3...)
  - `{slug}`: 2-4 word hyphenated descriptor (lowercase)
- **Examples**: 
  - `1-1-getting-started.md`
  - `2-3-advanced-patterns.md`
  - `3-1-intro-concepts.md`

### Quiz Naming
- **Pattern**: `quiz-{N}.md` where N matches module number
- **Location**: Root of corresponding module folder
- **Examples**: `quiz-1.md`, `quiz-5.md`

### Exercise Naming (if applicable)
- **Pattern**: `exercise-{M}-{L}.{ext}` or `solution-{M}-{L}.{ext}`
- **Examples**: `exercise-2-1.js`, `solution-2-1.js`

## Core Files

### 1. `.clinerules` File

This file teaches Claude Code how to interpret course commands and navigate the structure.

```
# Course Navigation System
# This file defines the interactive learning experience

## Command Definitions

### /start-{M}-{L}
Launches a specific lesson where M=module number, L=lesson number
Actions:
1. Read lessons/module-{M}/{M}-{L}-*.md
2. Display formatted content
3. Update .course-state.json with current position
4. Show available navigation commands at bottom

### /next
Advances to the next sequential lesson
Actions:
1. Read current position from .course-state.json
2. Increment lesson counter (or module if at end)
3. Display next lesson content
4. Update state
5. If last lesson, show completion message

### /prev
Returns to previous lesson
Actions:
1. Read current position from .course-state.json
2. Decrement lesson counter (or module if at start)
3. Display previous lesson content
4. Update state

### /quiz
Launches quiz for current module
Actions:
1. Read lessons/module-{M}/quiz-{M}.md
2. Display questions
3. Wait for user answers
4. Provide feedback
5. Update completion status if passed

### /progress
Shows completion status
Actions:
1. Read .course-state.json
2. Calculate percentage complete
3. List completed lessons
4. Show current position
5. Display next recommended lesson

### /reset
Clears all progress (requires confirmation)
Actions:
1. Ask for confirmation
2. Reset .course-state.json to initial state
3. Confirm reset complete

## State Management Rules
- Always update .course-state.json after navigation
- Track completion timestamps
- Mark lessons as 'completed' vs 'in-progress' vs 'not-started'
- Save quiz scores
- Persist user preferences if defined

## Content Display Rules
- Format markdown with proper hierarchy
- Highlight code blocks with syntax
- Show learning objectives first
- Display navigation commands at end
- Indicate current position (e.g., "Module 2, Lesson 3 of 5")

## Error Handling
- If lesson file not found, suggest /progress
- If user tries to skip ahead, allow but mark as warning
- If quiz attempted before completing lessons, recommend finishing module first
```

### 2. `.course-state.json` Schema

```json
{
  "version": "1.0.0",
  "currentModule": 1,
  "currentLesson": 1,
  "startedAt": null,
  "lastAccessedAt": null,
  "completed": [],
  "inProgress": [],
  "quizScores": {},
  "preferences": {
    "showHints": true,
    "autoAdvance": false
  }
}
```

**Field Definitions**:
- `currentModule`: Integer, tracks active module
- `currentLesson`: Integer, tracks active lesson within module
- `startedAt`: ISO timestamp of first `/start` command
- `lastAccessedAt`: ISO timestamp of most recent interaction
- `completed`: Array of strings like `["1-1", "1-2", "2-1"]`
- `inProgress`: Array of partially completed lessons
- `quizScores`: Object mapping quiz IDs to scores `{"quiz-1": 85, "quiz-2": 92}`
- `preferences`: User customization options

### 3. README.md Structure

```markdown
# [Course Title]

[Brief 2-3 sentence description of what this course covers]

## Prerequisites
- Software requirements (Node.js version, Claude Code subscription, etc.)
- Knowledge prerequisites
- Estimated time to complete

## Quick Start

```bash
cd ~/Documents && \
curl -L [RELEASE_URL] -o course.zip && \
unzip course.zip -d [course-folder] && \
cd [course-folder] && \
claude "/start-1-1"
```

## Course Structure

**Module 1: [Module Title]** - [brief description]
- Lesson 1.1: [title]
- Lesson 1.2: [title]
- Quiz 1

**Module 2: [Module Title]** - [brief description]
- Lesson 2.1: [title]
- ...

[Repeat for all modules]

## Available Commands

- `/start-{M}-{L}` - Jump to specific lesson
- `/next` - Advance to next lesson
- `/prev` - Go back to previous lesson
- `/quiz` - Take module quiz
- `/progress` - Check completion status
- `/reset` - Start over (requires confirmation)

## Learning Path

1. Start with `/start-1-1`
2. Complete each lesson in sequence
3. Take quizzes after finishing each module
4. Use `/progress` to track your journey

## Support

[Link to issues, discussions, or support channels]

## License

[License information]
```

### 4. Lesson Markdown Template

Each lesson file should follow this structure:

```markdown
# Module {M}, Lesson {L}: [Descriptive Title]

**Estimated Time**: [X] minutes  
**Difficulty**: [Beginner/Intermediate/Advanced]

---

## Learning Objectives

By the end of this lesson, you will:
- [Objective 1 - action verb + specific outcome]
- [Objective 2]
- [Objective 3]

---

## Introduction

[1-2 paragraph context-setting intro. Why this lesson matters, how it connects to previous content]

---

## Core Concepts

### [Concept 1 Name]

[Explanation of concept with examples]

```[language]
// Code example if applicable
```

### [Concept 2 Name]

[Explanation]

---

## Practical Application

### Example: [Scenario Name]

[Real-world example or case study demonstrating concepts]

```[language]
// Implementation example
```

---

## Common Pitfalls

- **[Pitfall 1]**: [Why it happens and how to avoid]
- **[Pitfall 2]**: [Explanation]

---

## Practice Exercise

**Challenge**: [Description of what to build/solve]

**Requirements**:
1. [Requirement 1]
2. [Requirement 2]
3. [Requirement 3]

**Hints**:
- [Hint 1]
- [Hint 2]

[If exercises folder exists: `See exercises/module-{M}/exercise-{M}-{L}.ext for starter code`]

---

## Key Takeaways

- [Takeaway 1 - concise summary point]
- [Takeaway 2]
- [Takeaway 3]

---

## Additional Resources

- [Resource title](URL) - Brief description
- [Resource title](URL) - Brief description

---

**Navigation**: `/next` | `/prev` | `/progress`  
**Current Position**: Module {M}, Lesson {L} of {TOTAL}
```

### 5. Quiz Markdown Template

```markdown
# Module {N} Assessment

**Quiz Type**: [Multiple Choice / Mixed / Practical]  
**Passing Score**: [X]%  
**Time Limit**: [Optional] [Y] minutes

---

## Instructions

[How to take the quiz, how scoring works, whether they can retake]

---

## Questions

### Question 1

[Question text]

**Options**:
A) [Option A]  
B) [Option B]  
C) [Option C]  
D) [Option D]

---

### Question 2

[Question text - could be code-based]

```[language]
// Code snippet to analyze
```

**Options**:
A) [Option A]  
B) [Option B]  
C) [Option C]  
D) [Option D]

---

[Repeat for all questions]

---

## Submission

Type your answers as a comma-separated list (e.g., "A,B,C,A,D")

---

## Answer Key & Explanations

[Include in a collapsible section or separate file]

<details>
<summary>Click to reveal answers</summary>

1. **[Correct Answer]** - [Explanation of why this is correct and others are wrong]
2. **[Correct Answer]** - [Explanation]
...

</details>

---

**Navigation**: `/next` (to proceed to next module) | `/progress`
```

## Implementation Steps

### Step 1: Define Course Scope
1. Determine total number of modules (recommended: 3-7)
2. Define lessons per module (recommended: 3-8)
3. Estimate total completion time
4. Identify prerequisite knowledge

### Step 2: Create Directory Structure
```bash
mkdir course-repo && cd course-repo
mkdir -p lessons/module-{1..N}
mkdir -p exercises/module-{1..N}  # if applicable
mkdir -p assets
mkdir -p scripts
```

### Step 3: Generate Core Files
1. Create `.clinerules` with course-specific commands
2. Initialize `.course-state.json` with default values
3. Write comprehensive README.md
4. Add `.gitignore`:
   ```
   node_modules/
   .DS_Store
   *.log
   .env
   .course-state.json  # User progress shouldn't be committed
   ```

### Step 4: Create Content
1. For each module:
   - Write lesson markdown files following template
   - Create quiz with 5-10 questions
   - Add exercises if applicable
2. Ensure consistent naming across all files
3. Cross-link related lessons in "Additional Resources"

### Step 5: Test Navigation
1. Initialize git repo: `git init`
2. Commit initial structure
3. Test all commands:
   - `/start-1-1` → should load first lesson
   - `/next` → should advance sequentially
   - `/quiz` → should load quiz after lessons
   - `/progress` → should show accurate completion
4. Verify state updates in `.course-state.json`

### Step 6: Package for Distribution
1. Create release:
   ```bash
   git tag -a v1.0.0 -m "Initial release"
   git push origin v1.0.0
   ```
2. Generate zip file:
   ```bash
   git archive --format=zip --output=complete-course.zip HEAD
   ```
3. Upload to GitHub Releases
4. Update README.md with correct download URL

### Step 7: Add Optional Enhancements

#### Script: `scripts/init.js`
```javascript
// Runs on first launch to personalize experience
const fs = require('fs');
const state = JSON.parse(fs.readFileSync('.course-state.json'));

if (!state.startedAt) {
  state.startedAt = new Date().toISOString();
  fs.writeFileSync('.course-state.json', JSON.stringify(state, null, 2));
  console.log('Welcome! Course initialized. Run /start-1-1 to begin.');
}
```

#### Script: `scripts/progress.js`
```javascript
// Calculate and display detailed progress
const fs = require('fs');
const state = JSON.parse(fs.readFileSync('.course-state.json'));

// Count total lessons by scanning lessons directory
// Calculate percentage complete
// Display formatted progress report
```

## Advanced Features

### Auto-Advancement
Modify `.clinerules` to add:
```
### /autoadvance [on|off]
Toggles automatic progression to next lesson after completion
Updates preferences.autoAdvance in state
```

### Bookmarking
Add to `.clinerules`:
```
### /bookmark [name]
Saves current position with optional name
Stored in .course-state.json bookmarks array
Can return via /goto-bookmark [name]
```

### Time Tracking
Enhance `.course-state.json`:
```json
{
  "timeTracking": {
    "1-1": 1200,  // seconds spent on lesson 1-1
    "1-2": 1800,
    ...
  }
}
```

### Interactive Code Execution
If course involves coding:
1. Add `exercises/` with starter code
2. Include test files with expected outputs
3. Create `/run-exercise` command that executes code
4. Auto-grade against test cases

## Quality Checklist

Before releasing:

- [ ] All lesson files follow naming convention
- [ ] `.clinerules` commands are clearly defined
- [ ] `.course-state.json` initializes correctly
- [ ] README.md has accurate quick-start instructions
- [ ] Each lesson has clear learning objectives
- [ ] Navigation commands work in all lessons
- [ ] Quizzes have answer keys
- [ ] No broken links in markdown
- [ ] Code examples are tested and functional
- [ ] Repository is properly tagged for release
- [ ] Download URL in README matches release
- [ ] `.gitignore` excludes user state files

## Example Implementation Timeline

**Day 1**: Structure & scaffolding
- Create directory tree
- Write `.clinerules`
- Set up state management
- Draft README

**Days 2-4**: Content creation
- Write all lesson markdown (3-5 lessons/day)
- Create quizzes
- Add code examples

**Day 5**: Testing & refinement
- Test all navigation paths
- Verify state updates
- Polish content
- Add exercises

**Day 6**: Packaging
- Create release
- Test installation flow
- Document edge cases
- Publish

## Tips & Best Practices

1. **Keep lessons focused**: 5-15 minutes of content per lesson
2. **Show, don't tell**: Use code examples liberally
3. **Progressive difficulty**: Each lesson builds on previous
4. **Consistent formatting**: Use templates religiously
5. **Test navigation**: Manually verify all command paths
6. **Version your content**: Tag releases for updates
7. **Gather feedback**: Add issue templates for learners
8. **Include solutions**: Don't make exercises frustrating
9. **Time estimates**: Be accurate so learners can plan
10. **Mobile-friendly**: Some users may use Claude Code on tablets

## Troubleshooting Common Issues

**Commands not working**:
- Verify `.clinerules` syntax (no extra spaces, correct indentation)
- Check file paths match exactly (case-sensitive)
- Ensure state file is valid JSON

**State not updating**:
- Confirm write permissions on `.course-state.json`
- Check for JSON syntax errors
- Verify Claude Code has file system access

**Lessons not found**:
- Double-check file naming matches pattern
- Ensure module folders exist
- Verify no typos in lesson references

**Quiz issues**:
- Confirm quiz file in correct module folder
- Check answer key format
- Verify question numbering

## License Considerations

Choose appropriate license:
- **MIT**: Maximum freedom for users
- **CC BY-SA**: For educational content
- **CC BY-NC**: Non-commercial education only

## Distribution Options

1. **GitHub Releases**: Standard approach shown above
2. **npm package**: `npm install -g your-course` for Node courses
3. **Direct download**: Host zip on personal site
4. **Git clone**: `git clone && cd && claude /start-1-1`

---

This framework is extensible. Adapt naming conventions, add features, or simplify based on your specific course needs. The core principle: make learning as frictionless as cloning a repo and running one command.