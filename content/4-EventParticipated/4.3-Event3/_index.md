---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “First Cloud AI Journey”

### Event Details

- **Date and time:** Saturday, October 24, 2026, 9:00 a.m. – 12:00 p.m.
- **Location:** Bitexco Financial Tower, 26th Floor, Ho Chi Minh City, Vietnam
- **Role:** Attendee

### Speakers

- **Thinh Nguyen** – STYL Solutions
- **Nghi Danh Hoang Hieu** – AI Engineer at Renova Cloud
- **Kieu Nguyen Dang Khoa** – Technical Lead, Digital Transformation at ACB

### Event Objectives

The First Cloud AI Journey meetup looked at how engineering teams take cloud and AI ideas and turn them into systems that actually run. Its five short sessions touched on Vietnamese voice AI, security boundaries for AI agents and cloud infrastructure, agent memory, and the operational habits required to use AI responsibly. Overall, it gave a hands-on view of how to design helpful AI experiences while keeping the underlying systems secure and under control.

### Key Highlights

- **Live demo of a Vietnamese Voice AI interviewer:** Thinh Nguyen introduced an AI interview system and showed it working on a real phone call. The AI ran a first-round screening interview in Vietnamese for a cloud engineer position, demonstrating how speech recognition, understanding, and spoken replies combine into one interaction with the user.
- **Cross-account access with AWS Organizations:** A security session looked at managing access between AWS accounts and stressed the need to define clear permissions and boundaries around cloud resources.
- **Security checks built into development:** Another session talked about scanning Infrastructure-as-Code in pull requests and attacking staging environments from the viewpoint of a hostile user to find weaknesses before release.
- **Memory for agents in production:** The AgentCore session explained short-term and long-term memory and raised the design questions that come with letting agents use context over time.
- **Operational guardrails for agents:** The final discussion dealt with tracking token usage per component, clearing out stale context, and stopping agents from performing destructive actions.

### What Was Learned

- **Latency shapes the user experience:** A voice assistant has to listen, understand, reply, and sound natural mid-conversation. Being accurate is not enough if delays make the conversation feel broken.
- **Autonomy requires clear limits:** Before hooking an AI tool up to real systems, a team should decide what it may access and which actions it may take.
- **Security is part of the development lifecycle:** Reviewing Infrastructure-as-Code during pull requests and running adversarial tests on staging helps catch risks sooner.
- **Agent memory has to be actively managed:** Short-term and long-term memory can make an agent more helpful, but the context it keeps must be relevant, up to date, and handled carefully.
- **Operational controls are essential:** Watching token consumption, dropping outdated context, and blocking destructive actions make AI systems more predictable and easier to manage.

### Applying to Work

- **Look at the whole interaction:** When assessing AI features for SecureLearn, judge response time and the overall user experience, not just how accurate the model is.
- **Define permissions before adding AI:** Spell out what an AI component can read or modify, and follow least privilege when connecting it to cloud resources.
- **Move security checks earlier:** Look into adding Infrastructure-as-Code reviews and adversarial testing to the development and staging process.
- **Manage context like any other resource:** If agent memory is used, decide what to keep, when it expires, and how to stop old or sensitive data from shaping later answers.
- **Watch usage and actions:** Keep track of AI-related costs and put safeguards in place so that any high-impact or destructive operation is properly reviewed first.

### Event Experience

**“First Cloud AI Journey”** helped me link what AI can do with the engineering effort needed to make it useful in the real world. The Vietnamese Voice AI demo was the most memorable part: Thinh Nguyen and his team showed the system carrying out a first-round interview over the phone, so conversational AI became something I could actually watch and listen to rather than just an idea.

The security and AgentCore talks rounded out the demo by focusing on everything that has to surround an AI feature in a real system. They made me think not only about what an agent is able to do, but also about what it should be allowed to do, which context it should keep, and how its usage should be tracked. Taken together, the sessions showed AI development as a mix of user experience, infrastructure, security, and continuous operations.

### Key Takeaways

- In voice AI, fast responses and natural conversation flow strongly affect how good the system feels.
- AI agents should work within clearly defined access and action limits.
- Security checks are most effective when they are part of the development and staging workflow.
- Agent memory, token usage, and potentially destructive actions all need deliberate operational controls.
- Going from an AI demo to a reliable system means paying attention to the entire experience and the infrastructure behind it.

### Event image
![event image](../../images/events/IMG_6240.jpeg)
