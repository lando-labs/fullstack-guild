# Fullstack Guild

**A CAMI Agent Collection for MERN Stack Development**

> **Status: Experimental**
> These agents are newly created and minimally tested. They serve as an example of a classic web development team structure using CAMI.

## What is This?

This guild mirrors a traditional fullstack development team - frontend, backend, database, DevOps, and QA specialists. It demonstrates how CAMI can organize agents like a dev team, each with clear responsibilities and expertise.

## Agents in This Guild

| Agent | Class | Purpose |
|-------|-------|---------|
| **react-frontend** | Technology Implementer | React components, hooks, state management, UI |
| **express-backend** | Technology Implementer | Express APIs, middleware, authentication, routing |
| **mongodb-specialist** | Technology Implementer | Schema design, queries, indexes, aggregations |
| **api-designer** | Strategic Planner | REST API design, contracts, versioning, documentation |
| **devops** | Technology Implementer | Docker, CI/CD, deployment, environment config |
| **fullstack-qa** | Technology Implementer | Unit tests, integration tests, E2E with Cypress |
| **architect** | Strategic Planner | System design, tech decisions, code organization |

## Tech Stack

- **Frontend**: React 18+, TypeScript, Tailwind CSS, React Query
- **Backend**: Node.js 20+, Express.js, TypeScript, Zod
- **Database**: MongoDB 7+, Mongoose, Redis
- **Testing**: Jest, React Testing Library, Cypress
- **DevOps**: Docker, GitHub Actions, Vercel/Railway

## Team Workflow

These agents work together like a real team:

```
┌─────────────┐     designs API      ┌─────────────────┐
│ api-designer│ ──────────────────►  │ express-backend │
└─────────────┘                      └────────┬────────┘
                                              │
┌─────────────┐     consumes API     ┌────────▼────────┐
│  architect  │ ◄─── coordinates ──► │ react-frontend  │
└─────────────┘                      └────────┬────────┘
                                              │
┌─────────────┐     stores data      ┌────────▼────────┐
│   devops    │ ◄─── deploys ─────── │mongodb-specialist│
└─────────────┘                      └─────────────────┘
        │
        └──────────► fullstack-qa (tests everything)
```

## How to Use

### With CAMI

```bash
# Add this source
cami source add https://github.com/lando-labs/fullstack-guild.git

# Deploy full team to a new project
cami deploy react-frontend express-backend mongodb-specialist fullstack-qa ~/my-app

# Or deploy specific roles
cami deploy express-backend mongodb-specialist ~/my-api
```

### Manual

Copy the agent `.md` files you need to your project's `.claude/agents/` directory.

## When to Use This Guild

- Starting a new MERN stack project
- Building REST APIs with Express
- Creating React SPAs with backend
- Learning fullstack development patterns

## License

MIT - Use freely, improve openly.

---

*Built with [CAMI](https://github.com/lando-labs/cami) - Claude Agent Management Interface*
