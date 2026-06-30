# Career Counselling Portal - System Actors

## 1. End Users (Students)

**Description:** Primary users of the platform seeking career guidance and university recommendations.

**Characteristics:**
- Age: 17-25 years
- Educational Level: High school or undergraduate
- Tech Savviness: Moderate to High
- Primary Device: Desktop, Mobile, Tablet

**Responsibilities:**
- Create and maintain user profile
- Input academic information
- Search for universities
- Review recommendations
- Provide feedback on universities
- Access customer support
- File complaints if needed
- Logout when finished

**Goals:**
- Find suitable universities matching their profile
- Get personalized career guidance
- Compare different educational options
- Make informed decisions about higher education

**System Access Level:** Student (Read/Write limited data)

---

## 2. Education Institutions

**Description:** Universities and educational establishments registered on the platform.

**Characteristics:**
- Types: Government, Private, Deemed Universities
- Size: Various (small colleges to large universities)
- Geographic: National and International

**Responsibilities:**
- Register institution on platform
- Maintain accurate institution information
- Update course offerings and streams
- Manage infrastructure details
- Respond to student inquiries
- View student engagement metrics
- Update fees and admission criteria

**Goals:**
- Attract qualified student applications
- Increase visibility among target students
- Streamline admission process
- Gather student feedback

**System Access Level:** Institution (Read/Write institution data only)

---

## 3. Customer Support Team

**Description:** Dedicated team handling student inquiries and complaints.

**Characteristics:**
- Team Size: Variable (2-50 members)
- Work Hours: 24/7 support model
- Training: Customer service, domain knowledge
- Availability: Chat, Email, Ticket system

**Responsibilities:**
- Respond to student support tickets
- Handle complaints and escalations
- Provide platform guidance
- Troubleshoot technical issues
- Update FAQ and knowledge base
- Track ticket status and resolution time
- Escalate critical issues to management

**Goals:**
- Maintain high customer satisfaction
- Resolve issues within SLA
- Reduce response time
- Improve platform usability based on feedback

**System Access Level:** Support (Read/Write tickets and complaints)

---

## 4. Platform Developer

**Description:** Technical team responsible for developing and maintaining the platform.

**Characteristics:**
- Skills: Full-stack development, Database design
- Experience: 3-10+ years
- Tools: Git, Docker, CI/CD pipelines
- Environment: Development, Staging, Production

**Responsibilities:**
- Develop new features
- Fix bugs and issues
- Optimize database performance
- Implement security measures
- Manage API integrations
- Deploy code to production
- Monitor system health
- Perform code reviews

**Goals:**
- Ensure platform stability and performance
- Implement new features on time
- Maintain code quality
- Scale platform for growing users

**System Access Level:** Admin (Full access to code, database, and configuration)

---

## 5. Platform Designer

**Description:** UX/UI design team focused on user experience and interface design.

**Characteristics:**
- Skills: UI/UX, Wireframing, Prototyping
- Tools: Figma, Adobe XD, Sketch
- Research: User testing, Feedback analysis
- Focus: Usability, Accessibility

**Responsibilities:**
- Design user interfaces
- Create wireframes and prototypes
- Conduct user research
- Perform usability testing
- Ensure responsive design
- Maintain design consistency
- Gather user feedback
- Iterate on designs

**Goals:**
- Create intuitive user experience
- Improve user engagement
- Increase platform adoption
- Reduce user friction

**System Access Level:** Designer (Read access to gather feedback)

---

## 6. Investor or Funding Entities

**Description:** Financial backers and stakeholders funding the platform development.

**Characteristics:**
- Type: VCs, Angel Investors, Government funding
- Focus: ROI, Market growth
- Involvement: Strategic decisions

**Responsibilities:**
- Fund platform development
- Review business metrics
- Monitor financial reports
- Provide strategic guidance
- Attend board meetings
- Review growth plans
- Make investment decisions

**Goals:**
- Maximize return on investment
- Ensure sustainable growth
- Expand market reach
- Achieve profitability targets

**System Access Level:** Executive (Read-only analytics and reports)

---

## 7. User Community

**Description:** Active platform users who contribute through feedback and engagement.

**Characteristics:**
- Engagement Level: High
- Contribution: Reviews, Ratings, Comments
- Influence: Peer recommendations

**Responsibilities:**
- Share university reviews and ratings
- Provide feedback on institutions
- Help other students with advice
- Participate in forums and discussions
- Report inappropriate content
- Contribute to FAQ section
- Share success stories

**Goals:**
- Help fellow students make informed choices
- Build community trust
- Create valuable peer-reviewed content
- Support platform growth

**System Access Level:** User (Read/Write community content)

---

## 8. Platform Administrator

**Description:** Senior administrator managing overall platform operations.

**Characteristics:**
- Role: Strategic management
- Authority: Full system access
- Decision Making: Critical business decisions

**Responsibilities:**
- Manage user roles and permissions
- Configure system settings
- Monitor overall platform health
- Handle escalations
- Manage university approvals
- Generate reports
- Plan platform improvements

**Goals:**
- Ensure smooth platform operations
- Maintain data integrity
- Enforce policies and standards
- Monitor platform performance

**System Access Level:** Super Admin (Full access)

---

## Actor Interactions

```
┌─────────────────────────────────────────────────────────────┐
│                    CAREER COUNSELLING PORTAL                │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   STUDENTS   │  │ INSTITUTIONS │  │  SUPPORT     │    │
│  │              │  │              │  │  TEAM        │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│         │                 │                 │              │
│         │                 │                 │              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  DESIGNERS   │  │ DEVELOPERS   │  │  ADMIN       │    │
│  │              │  │              │  │              │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│         │                 │                 │              │
│         └─────────────────┼─────────────────┘              │
│                           │                                │
│                    ┌──────────────┐                        │
│                    │   COMMUNITY  │                        │
│                    │              │                        │
│                    └──────────────┘                        │
│                           │                                │
│                    ┌──────────────┐                        │
│                    │  INVESTORS   │                        │
│                    │              │                        │
│                    └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Access Control Matrix

| Actor | View Users | Manage Users | View Uni | Manage Uni | Support | Complaints | Analytics | Reports |
|-------|-----------|-------------|----------|-----------|---------|-----------|-----------|---------|
| Student | Own Only | Own Only | Yes | No | Yes | Yes | Own Only | No |
| Institution | No | No | Own Only | Own Only | Limited | Limited | Own Only | Own Only |
| Support | Yes | No | Yes | No | Yes | Yes | Yes | No |
| Developer | Yes | Yes | Yes | Yes | No | No | Yes | Yes |
| Designer | Limited | No | Yes | No | Limited | Limited | Yes | Limited |
| Investor | No | No | No | No | No | No | Yes | Yes |
| Community | Limited | No | Yes | No | No | No | No | No |
| Admin | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

---

## Communication Channels

- **Students ↔ Support Team:** Chat, Email, Tickets, FAQ
- **Students ↔ Community:** Forums, Reviews, Comments
- **Students ↔ Institutions:** Inquiry Form, Direct Contact
- **Developers ↔ Designers:** Design Review, Feedback Sessions
- **Admin ↔ All:** Notifications, Reports, Announcements
- **Investors ↔ Admin:** Monthly Reports, Board Meetings

---

## Constraints and Limitations

1. **Students:** Limited to viewing own data, read-only for university data
2. **Institutions:** Cannot access other institution data
3. **Support Team:** Cannot modify user core account data
4. **Developers:** Must follow security and code review protocols
5. **Designers:** Access limited to public-facing elements
6. **Investors:** View-only access to analytics and reports
7. **Community:** Cannot delete or modify other users' content
