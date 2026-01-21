# TaskFlow Team - Key Personas

## Engineering Team

### Sarah Chen - VP of Engineering
**Background**: Former tech lead at Dropbox, 12 years of experience building scalable systems

**Responsibilities**:
- Overall technical strategy and architecture decisions
- Team hiring and mentorship
- Setting engineering culture and best practices
- Stakeholder communication with CEO and board

**Current Focus**: Leading the TypeScript migration and real-time infrastructure overhaul

**Communication Style**: Direct, data-driven, appreciates thorough documentation

**Quote**: *"We're not building a prototype anymore. Every technical decision we make today affects our ability to scale to 10,000 customers next year."*

---

### Marcus Rodriguez - Senior Backend Engineer (Your Mentor)
**Background**: 8 years of Node.js experience, previously at Stripe

**Responsibilities**:
- Backend API architecture
- Database schema design
- Mentoring junior engineers
- Code review and technical standards

**Current Projects**:
- Refactoring authentication system to support SSO
- Optimizing slow database queries
- Documenting API patterns for the team

**Teaching Style**: Hands-on, encourages experimentation, always asks "Why did you choose that approach?"

**Quote**: *"Good code isn't about being clever - it's about being obvious. Your teammates should understand it in 30 seconds."*

---

### Priya Patel - Senior Frontend Engineer
**Background**: 6 years of React experience, strong in performance optimization

**Responsibilities**:
- React component architecture
- State management (migrating from Redux to Zustand)
- Frontend build tooling and performance
- Accessibility compliance

**Current Projects**:
- Building the new real-time UI components
- Implementing optimistic updates for better UX
- TypeScript conversion of frontend codebase

**Communication Style**: Collaborative, loves pair programming, detail-oriented

**Quote**: *"The backend API can be perfect, but if the frontend doesn't handle errors gracefully, users will still have a bad experience."*

---

### Alex Kim - DevOps Engineer
**Background**: 5 years in infrastructure, expert in AWS and containerization

**Responsibilities**:
- CI/CD pipelines
- Production infrastructure
- Monitoring and alerting
- Database backups and disaster recovery

**Current Projects**:
- Migrating from AWS to a hybrid Railway/Vercel setup
- Setting up WebSocket infrastructure
- Improving deployment speed (currently 12 minutes)

**Communication Style**: Pragmatic, always thinking about "what breaks in production?"

**Quote**: *"Your code works on your machine? Great. Now let's make sure it works at 3 AM when you're asleep and the site is down."*

---

### Jordan Lee - Junior Backend Engineer
**Background**: Bootcamp graduate, 1 year of professional experience, eager to learn

**Responsibilities**:
- Bug fixes and small features
- Writing tests
- Documentation improvements
- Learning from senior engineers

**Current Learning Goals**:
- Understanding TypeScript advanced types
- Learning database optimization
- Getting better at code reviews

**Communication Style**: Asks lots of questions, takes detailed notes, appreciative of guidance

**Quote**: *"I'm still figuring out the difference between when to use an interface vs a type in TypeScript. There's so much to learn!"*

---

## Product Team

### Emily Watson - Head of Product
**Background**: 7 years in product management at Asana and Notion

**Responsibilities**:
- Product strategy and roadmap
- Customer feedback synthesis
- Feature prioritization
- Cross-functional team coordination

**What She Cares About**:
- Shipping features that customers actually use
- Time-to-market vs technical perfection balance
- Data on feature adoption and user satisfaction

**Communication Style**: Customer-focused, pushes back on over-engineering

**Quote**: *"I don't care how elegant the code is if it takes 6 months to ship and solves a problem only 5% of users have."*

---

### David Park - Product Designer
**Background**: 5 years in SaaS design, formerly at Figma

**Responsibilities**:
- UI/UX design for new features
- Design system maintenance
- User research and testing
- Prototyping and interaction design

**Current Projects**:
- Designing the real-time collaboration indicators
- Updating the task detail modal
- Creating mobile app designs

**Communication Style**: Visual thinker, loves whiteboarding, appreciates engineer input

**Quote**: *"The best designs are invisible. Users shouldn't think about how to use TaskFlow - it should just make sense."*

---

## Customer Success

### Rachel Thompson - Customer Success Lead
**Background**: 4 years in SaaS customer success, previously at HubSpot

**Responsibilities**:
- Onboarding new customers
- Handling escalations
- Collecting product feedback
- Reducing churn

**Current Pain Points She's Hearing**:
- "Customers are complaining about lag when 10+ people are on the same board"
- "Enterprise prospects keep asking about SSO - we're losing deals"
- "Users don't understand the difference between workspace and project permissions"

**Communication Style**: Empathetic, translates customer pain into engineering requirements

**Quote**: *"When a customer says 'the app is slow,' they usually mean one specific interaction feels laggy. We need to dig into what they're actually doing."*

---

## Your Role

**You**: New Backend Engineer joining the team

**Onboarding Plan**:
- Week 1-2: Set up development environment and complete this course
- Week 3: Shadow Marcus on code reviews and pair programming
- Week 4: Ship your first feature (small API improvement)
- Month 2: Take ownership of a feature from design to deployment

**What Success Looks Like**:
- You can navigate the codebase independently
- You write TypeScript with strict mode enabled
- You understand the product well enough to question requirements
- You ship code that doesn't break in production
- You help mentor the next engineer who joins

**Team Expectations**:
- Write tests for your code
- Document complex logic
- Ask questions in public Slack channels (helps everyone learn)
- Participate in code reviews (reviewing others' code is how you learn)
- Ship incrementally (small PRs are easier to review)

---

## Team Culture Notes

### Code Review Culture
- All code must be reviewed by at least one senior engineer
- Reviews focus on: correctness, readability, performance, security
- Junior engineers are encouraged to review senior code (great learning opportunity)
- Average PR turnaround: 4 hours

### Meetings
- Daily standups: 9:30 AM PT (15 minutes, async in Slack on Fridays)
- Sprint planning: Every 2 weeks (2 hours)
- Retros: End of each sprint (1 hour)
- 1-on-1s with manager: Weekly (30 minutes)

### Communication Norms
- Slack is primary tool (expect responses within 2 hours during work hours)
- GitHub for all code discussions
- Notion for documentation
- Loom videos for complex explanations
- Avoid meetings when async communication works

### Tech Stack Principles
- "Boring technology" over cutting-edge (reliability matters)
- TypeScript everywhere (JavaScript is being phased out)
- Monorepo preferred over many repos
- Automated testing is non-negotiable
- Code should be self-documenting (comments explain "why," not "what")

---

*These personas are fictional and created for educational purposes in this course.*
