# EXBanka 4: Backend
 
Backend of *AnkaBanka*, a multi-portal banking and equity trading platform with separate portals for clients and bank employees. It is a Go microservices system where the services talk to each other over gRPC, and an API Gateway is the only service exposed over HTTP.
 
## About the project
 
This project was built by a five-member team during the *Software Engineering* course at the School of Computing (Računarski fakultet), as an academic R&D experiment in an **AI-first workflow**. Most of the implementation was done with Claude Code, while the team focused on breaking down banking requirements, guiding and reviewing the generated code, debugging, and keeping the project organized in weekly Agile/Scrum sprints tracked with GitHub Issues.
 
## Features
 
- Employee and client authentication with JWT and role-based access (admin, supervisor, employee, client)
- Bank accounts, payments, transfers and saved recipients
- Payment cards (request, block, limits)
- Currency exchange and conversion
- Loans (applications, approval, installments)
- Securities and stock exchanges, buy and sell orders, and portfolios
- OTC negotiations between users
- Investment funds
- Two-factor approvals for sensitive actions, using the mobile app
- Email notifications (account activation, password reset)
 
## Architecture
 
```
Frontend / Mobile ──HTTP──▶ API Gateway ──gRPC──▶ Microservices ──▶ PostgreSQL (one DB per service)
                                                        │
                                                        └──▶ RabbitMQ ──▶ Email service
```
## Related Repositories

- [Frontend](https://github.com/RAF-SI-2025/EXBanka-4-Frontend): React web app with the client and employee portals
- [Infrastructure](https://github.com/RAF-SI-2025/EXBanka-4-Infrastructure): Docker Compose setup for the full stack
- [Mobile](https://github.com/RAF-SI-2025/EXBanka-4-Mobile): Mobile app for confirming payments
 
## My Contribution
 
I worked across the stack as one of five team members: breaking down complex banking requirements, guiding AI-driven feature implementation, debugging application flows, configuring Docker Compose and CI/CD pipelines and helping managing the weekly sprints through GitHub Issues.
