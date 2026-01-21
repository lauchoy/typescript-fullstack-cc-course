# TaskFlow Inc. - Company Overview

## Company Profile

**Name**: TaskFlow Inc.
**Industry**: SaaS / Project Management Software
**Founded**: 2021
**Headquarters**: San Francisco, CA
**Size**: 45 employees
**Funding**: Series A ($8M)

## Mission Statement

"Empower teams to collaborate seamlessly with intuitive project management tools that adapt to how you work."

## Company History

TaskFlow was founded by three former software engineers who experienced frustration with existing project management tools. They noticed that most solutions were either too simple (lacking advanced features) or too complex (overwhelming for small teams).

The founders built TaskFlow to bridge this gap - a tool that's powerful enough for growing startups but simple enough to onboard in minutes.

## Current State

**Revenue**: $2.1M ARR (Annual Recurring Revenue)
**Customers**: 450 companies (ranging from 5-person startups to 200-person scale-ups)
**Growth Rate**: 15% month-over-month
**Churn Rate**: 4% monthly

## Technical Stack

- **Backend**: Node.js + TypeScript (migration from JavaScript in progress)
- **Frontend**: React (legacy parts in Vue.js)
- **Database**: PostgreSQL
- **Hosting**: AWS (considering migration to Railway/Vercel)
- **Real-time**: Currently using polling; planning WebSocket implementation

## Organizational Structure

### Engineering Team (12 people)
- **Backend**: 5 engineers
- **Frontend**: 4 engineers
- **DevOps**: 1 engineer
- **QA**: 2 engineers

### Product Team (8 people)
- Product Managers: 3
- Designers: 3
- Product Analysts: 2

### Business Teams (25 people)
- Sales: 10
- Marketing: 8
- Customer Success: 5
- Operations: 2

## Current Challenges

1. **Technical Debt**: The original codebase was built quickly without TypeScript, causing maintenance issues
2. **Scale**: Real-time collaboration is sluggish with 50+ users in a project
3. **Mobile**: Current mobile experience is just a responsive web app, not native
4. **Integrations**: Customers request integrations with Slack, GitHub, Jira, etc.
5. **Enterprise Features**: Need SSO, advanced permissions, audit logs for enterprise clients

## Business Goals (2024)

1. Reach $5M ARR by end of year
2. Launch mobile apps (iOS & Android)
3. Complete TypeScript migration
4. Implement real-time WebSocket collaboration
5. Close 3 enterprise deals ($100K+ contracts)
6. Reduce churn to under 3%

## Engineering Priorities

### Q1 2024
- **TypeScript Migration**: Convert remaining 40% of codebase
- **Real-time Infrastructure**: Replace polling with WebSockets
- **Performance**: Reduce API response times by 30%

### Q2 2024
- **Authentication Overhaul**: Implement SSO (SAML, OAuth)
- **Advanced Permissions**: Role-based access control (RBAC)
- **API Documentation**: OpenAPI/Swagger docs for enterprise customers

## Company Culture

- **Remote-first**: 60% of team works remotely
- **Async communication**: Heavy use of Slack, Linear, Notion
- **Continuous deployment**: 10-15 deploys per day
- **Data-driven**: All features tracked with analytics
- **Customer-centric**: Engineering team shadows customer success calls monthly

## Technology Decisions

The company is in the middle of a significant technical modernization:

1. **JavaScript → TypeScript**: To catch errors earlier and improve maintainability
2. **Polling → WebSockets**: To enable true real-time collaboration
3. **Monolith → Microservices**: Considering breaking apart the backend (not decided yet)
4. **REST → GraphQL**: Exploring GraphQL for mobile apps

## Competitive Landscape

**Main Competitors**:
- **Asana**: Dominant player, but expensive and complex
- **Monday.com**: Strong marketing, but inflexible workflows
- **Trello**: Simple but lacks advanced features
- **Linear**: Fast but developer-focused (not for general teams)

**TaskFlow's Differentiation**:
- Fast and responsive UI
- Flexible workflows (kanban, list, timeline views)
- Affordable pricing ($10/user/month vs $25+ for competitors)
- Great API for custom integrations

## Customer Segments

1. **Startups (5-20 people)**: 60% of customers, price-sensitive, need simplicity
2. **Scale-ups (20-100 people)**: 30% of customers, need advanced features
3. **Enterprises (100+ people)**: 10% of customers, high expectations, willing to pay premium

## Metrics That Matter

- **Daily Active Users (DAU)**: 12,500
- **Weekly Active Users (WAU)**: 28,000
- **Average Revenue Per User (ARPU)**: $15/month
- **Customer Acquisition Cost (CAC)**: $250
- **Lifetime Value (LTV)**: $1,800
- **LTV:CAC Ratio**: 7.2 (healthy)

---

*This company context is fictional and created for educational purposes in this course.*
