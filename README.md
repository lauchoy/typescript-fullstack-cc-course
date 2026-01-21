# TypeScript Full-Stack Development Course

An interactive, guided learning experience for building production-quality TypeScript applications. Learn by building TaskFlow's real-time collaboration API from scratch.

## 🎯 What You'll Build

By the end of this course, you'll have built a complete task management API with:

- ✅ **Backend**: Node.js + Express with TypeScript (strict mode)
- ✅ **Database**: PostgreSQL with Prisma ORM
- ✅ **Authentication**: JWT-based auth with refresh tokens
- ✅ **Authorization**: Role-based access control (RBAC)
- ✅ **Real-time**: WebSocket communication for live updates
- ✅ **API Design**: RESTful endpoints with validation and error handling
- ✅ **Testing**: Unit and integration tests with Jest
- ✅ **Deployment**: Production-ready CI/CD pipeline

## 🚀 Quick Start

```bash
# Clone and enter the course directory
cd path/to/claude-code-typescript-project

# Start the course with Claude Code
/start
```

That's it! Claude (playing the role of Marcus, your mentor) will guide you through every step.

## 📚 Course Structure

### Module 1: Foundation & Backend Core (6 lessons)
1. Project Setup & TypeScript Configuration
2. Monorepo Organization Best Practices
3. Express Server with TypeScript
4. Database Schema Design with Prisma
5. Building REST API with Validation
6. Centralized Error Handling & Logging

### Module 2: Authentication & Advanced Backend (6 lessons)
1. JWT Authentication System
2. Authentication Middleware
3. Role-Based Access Control (RBAC)
4. Advanced Query Patterns (Filtering, Sorting, Pagination)
5. WebSocket Real-Time Communication
6. Backend Testing with Jest

### Module 3: Frontend Development (Coming Soon)
- React with TypeScript
- State management
- Real-time UI integration

### Module 4: Testing & Deployment (Coming Soon)
- Integration testing
- CI/CD with GitHub Actions
- Production deployment

## 🎓 How This Course Works

This is NOT a traditional documentation repository. It's an **interactive guided learning system** where Claude acts as your mentor.

### The Learning Experience

1. **Type `/start` or `/start-1-1`** to begin a lesson
2. **Claude becomes Marcus**, your senior engineer mentor at TaskFlow
3. **Follow step-by-step instructions** to build real code in `your-work/`
4. **Claude verifies your work** before moving to the next step
5. **Get instant feedback** and guidance when stuck
6. **Reference deep-dive materials** in REFERENCE_GUIDE.md files

### Commands

- **`/start`** - Start from the beginning (Module 1.1)
- **`/start-{M}-{L}`** - Jump to a specific lesson (e.g., `/start-1-3`)
- **`/help`** - Show available commands

## 💡 Learning Philosophy

### Context-Driven Learning

You're not just learning TypeScript in a vacuum - you're joining TaskFlow, a fictional SaaS company with real challenges:

- **Real Company Context**: 45-person startup, Series A funded, scaling challenges
- **Real Technical Debt**: Migrating from JavaScript to TypeScript
- **Real Product Requirements**: Building features customers actually need
- **Real Team Dynamics**: Engineering, product, and business perspectives

### Practical Over Theoretical

Every concept is tied to production scenarios:

- Why strict mode? *"Last year's null reference bug cost us $50K in refunds"*
- Why proper error handling? *"3 AM production fires are career-limiting"*
- Why testing? *"Untested code breaks in the worst possible moments"*

### Verification-Based Progression

Claude checks your work at each step:

- ✅ File created? Claude verifies it exists
- ✅ Code compiles? Claude runs TypeScript compiler
- ✅ Tests pass? Claude runs the test suite

You can't skip ahead until fundamentals are solid.

## 📁 Repository Structure

```
claude-code-typescript-project/
├── README.md                        # You are here
├── CLAUDE.md                        # Global instructions for Claude (always active)
├── .claude/commands/                # Navigation commands
│   ├── start.md
│   ├── start-1-1.md
│   └── help.md
├── course-materials/
│   └── course-structure.json        # Course navigation registry
├── company-context/                 # Fictional TaskFlow company
│   ├── COMPANY.md                   # Company background & challenges
│   ├── PRODUCT.md                   # Product features & roadmap
│   └── PERSONAS.md                  # Team members & their roles
├── lesson-modules/                  # Individual lessons
│   ├── 1.1-project-setup/
│   │   ├── CLAUDE.md                # Teaching script for Claude
│   │   └── REFERENCE_GUIDE.md       # Technical deep-dive content
│   ├── 1.2-monorepo-structure/
│   └── ...
└── your-work/                       # YOUR workspace - create files here
```

## 🎯 Prerequisites

### Required

- **Claude Code CLI** installed and authenticated
- **Node.js** 18+ installed
- **npm** or **yarn** package manager
- **Git** for version control
- **Basic JavaScript knowledge** (variables, functions, promises)

### Helpful (But Not Required)

- Command line comfort (cd, ls, mkdir)
- Text editor experience (VS Code recommended)
- Familiarity with REST APIs
- Understanding of relational databases

## 🧠 What Makes This Different

### Traditional Courses

- Read documentation
- Watch videos
- Copy/paste code
- Hope it works
- Get stuck with no help

### This Course

- Interactive guided experience
- Real-time mentor feedback
- Verification at each step
- Contextual help when stuck
- Production-quality patterns

## 📖 Company Context

You're joining **TaskFlow Inc.**, a project management SaaS company:

- **Stage**: Series A ($8M funding)
- **Team**: 45 employees (12 engineers)
- **Customers**: 450 companies, $2.1M ARR
- **Growth**: 15% month-over-month
- **Challenge**: Migrating from JavaScript to TypeScript
- **Your Role**: New backend engineer working on the task management API

**Your Mentor**: Marcus Rodriguez, Senior Backend Engineer (8 years experience, ex-Stripe)

## 🎓 Learning Outcomes

After completing this course, you'll be able to:

- ✅ Build type-safe TypeScript backends with strict mode
- ✅ Design normalized database schemas with Prisma
- ✅ Implement secure JWT authentication flows
- ✅ Create RESTful APIs with proper validation and error handling
- ✅ Write meaningful tests that catch real bugs
- ✅ Set up WebSocket real-time communication
- ✅ Deploy production-ready applications
- ✅ Make architectural decisions with confidence
- ✅ Debug TypeScript compilation errors
- ✅ Write code that passes senior engineer review

## 💬 Support & Community

- **Questions during lessons**: Ask Marcus (Claude) directly - that's what mentors are for!
- **Course issues**: Open an issue in this repository
- **Improvements**: Pull requests welcome!

## 🏗️ Development Status

- ✅ **Module 1**: Complete (6 lessons)
- 🚧 **Module 2**: In development (6 lessons planned)
- 📋 **Module 3**: Planned (Frontend with React)
- 📋 **Module 4**: Planned (Testing & Deployment)

## 🚦 Ready to Start?

```bash
# Make sure you're in the project directory
cd claude-code-typescript-project

# Start your journey
/start
```

Marcus is waiting to meet you. Let's build something great! 🚀

---

## 📝 License

This course is open source and available for educational use.

## 🙏 Credits

Created for engineers who want to learn TypeScript the right way - by building real, production-quality applications.

---

**Questions?** Just ask Marcus when you start the course. He's been expecting you.
