# Reuven Attias — Computer Science ePortfolio

Southern New Hampshire University | CS 499 Computer Science Capstone

[Professional Self-Assessment](#professional-self-assessment) · [Code Review](#code-review) · [Software Design and Engineering](#software-design-and-engineering) · [Algorithms and Data Structures](#algorithms-and-data-structures) · [Databases](#databases)

## Professional Self-Assessment

When I began my Bachelor of Science in Computer Science at Southern New Hampshire University in October 2024, I had no programming experience. I'd spent years working in real estate and property management, but becoming a father made me reevaluate what I wanted from my career. I wanted greater stability, opportunities for growth, and the flexibility to be present in my daughter's life. I chose computer science for practical reasons and pursued a concentration in Information Security with the intention of working in cybersecurity. What surprised me was how much I enjoyed software development. As I got further into the program, I started to see it as a better fit for my long-term goals.

I've worked alongside my father managing commercial properties at Darn Properties, LLC for nearly a decade, and I've noticed a difference in how I approach my responsibilities since beginning this program. Whether I'm reviewing commercial leases, researching zoning regulations, or interpreting engineering plans, I'm much more comfortable working with complicated information than I used to be. I certainly don't have all the answers, but I've become better at asking questions, finding reliable information, and working through unfamiliar problems independently. Learning how to research and learn has probably been the most valuable part of this degree.

### Collaboration and Communication

Working in commercial property management has given me considerable experience collaborating with people who have different areas of expertise. Recently, what began as a clogged pipe in a coffee shop at my father's commercial plaza led to the discovery of deteriorating cast-iron pipes throughout several restaurant units. My father and I worked together to coordinate the investigation and repairs over the course of about a month.

We worked with a drain service specialist, a plumber, an excavation contractor, and several restaurant owners. Camera inspections allowed us to determine which sections of pipe needed to be replaced, while coordinating the repairs required arranging access to occupied units and minimizing disruptions to the tenants' businesses. We also addressed grease trap maintenance with the restaurant owners, replacing one grease trap and establishing regular cleaning schedules to help prevent similar problems. Our contractors needed to understand the technical findings and scope of the repairs, while our tenants were more concerned with scheduling, costs, and how the work would affect their businesses.

In CS 250: Software Development Lifecycle, I examined similar principles through a simulated Scrum project for SNHU Travel. I learned how clearly defined roles, user stories, acceptance criteria, and regular feedback keep development aligned with stakeholder expectations. One scenario involved a request for an additional feature midway through a sprint. Rather than disrupting the work already underway, the request was added to the product backlog for consideration in a future sprint. Although property management and software development are very different fields, both require people with different areas of expertise to work together, establish priorities, and make informed decisions. My coursework has helped me understand how the collaborative skills I've developed professionally can be applied to a software development environment.

I've also become more comfortable communicating technical information through written documentation, presentations, and visual representations of software designs. My capstone code review required me to explain how existing applications work, identify their limitations, and present my proposed enhancements. I wanted someone reviewing my work to understand what I planned to change and why those changes were necessary. Communicating with another developer may require a detailed explanation of the code, while a manager or customer may be more interested in how a proposed change will affect the application's functionality, security, or performance. Knowing how to make that distinction is an important part of being an effective software engineer.

### Technical and Professional Development

In CS 300: Data Structures and Algorithms, I developed a course planning application in C++ using a binary search tree. The application reads course information from a CSV file and allows users to retrieve individual course titles and prerequisites or display the complete course list in alphanumeric order. A binary search tree was useful because it supported both individual searches and sorted traversal, although its search efficiency depends on how the tree is structured. This project taught me to consider how an application needs to access and process information when selecting a data structure rather than simply choosing one that works.

In CS 340: Client/Server Development, I developed an interactive dashboard for Grazioso Salvare, a fictional organization looking to identify dogs suitable for rescue training. I created a reusable Python module to perform create, read, update, and delete (CRUD) operations in MongoDB and built a dashboard using Dash that included rescue-specific filters, an interactive data table, a breed distribution chart, and a geolocation map. Separating the database operations from the user interface made the application easier to maintain and allowed the database module to be reused. What I enjoyed most about this project was taking a collection of database records and presenting them in a way that someone without technical knowledge of databases could use to make decisions.

CS 320: Software Testing, Automation, and Quality Assurance changed how I evaluate the software I develop. While developing contact, task, and appointment services in Java, I used JUnit to test both valid and invalid inputs, including appointments with dates in the past and contacts with improperly formatted phone numbers. I learned to write tests based on the software requirements rather than my expectations of how the code should behave. It's easy to assume that code you've written works correctly, but deliberately looking for ways it might fail requires a different mindset.

That mindset also applies to security. In CS 305: Software Security, I configured a Spring Boot application to use HTTPS with a development certificate, generated a checksum to verify the integrity of the compiled application, and incorporated OWASP Dependency-Check to identify known vulnerabilities in third-party dependencies. I then verified that the application continued to function correctly after the security changes. This made me more aware of the risks introduced by the components an application relies on, not just the code I've written myself. Although I've decided to pursue software engineering rather than a dedicated cybersecurity role, my Information Security concentration has taught me to consider security throughout software development rather than addressing it after an application has been built.

### Professional Goals

My proudest accomplishment during this program has been gaining acceptance into Boston University's Master of Science in Software Engineering for Artificial Intelligence program. When I returned to school, pursuing a graduate degree wasn't something I'd envisioned. The confidence I've gained throughout my undergraduate education has changed what I believe I'm capable of accomplishing academically and professionally.

My immediate goal is to begin working as a software engineer while continuing my education at Boston University. I'm interested in developing reliable, secure applications that incorporate artificial intelligence. I want to better understand how to integrate AI into software, when its use is appropriate, and when a simpler approach might be more effective. My experience in property management has given me an appreciation for the practical challenges businesses face, and I'd like to use my technical skills to help address those challenges.

I believe the combination of my technical education and professional experience is one of my greatest strengths as I prepare to enter the field. My years in property management and real estate have taught me to consider the needs of the people I'm working with, while my coursework has taught me to evaluate technical decisions through testing rather than relying on assumptions. I want to develop software that people find useful and can depend on.

### ePortfolio Overview

For my capstone, I selected two projects from previous courses to demonstrate my growth across three areas of computer science: software design and engineering, algorithms and data structures, and databases. These projects reflect my interests in application development, artificial intelligence, and security.

My software design and engineering enhancement focuses on Travlr Getaways, a full-stack travel application originally developed in CS 465 using the MEAN stack (MongoDB, Express.js, Angular, and Node.js). I expanded the application to include a reservation management system in which customers can request reservations, view their booking histories, and cancel pending requests, while administrators can approve or reject them. Implementing this functionality required developing new REST API endpoints and integrating the reservation workflow across the customer interface, administration dashboard, and backend. During my original code review, I identified that the application authenticated users but didn't distinguish between their permissions. I addressed this by implementing server-side role-based authorization to restrict administrative operations, along with ownership checks to ensure customers could only access their own reservations.

For my algorithms and data structures enhancement, I revisited Treasure Maze, a reinforcement learning project originally completed in CS 370. I implemented A\* pathfinding alongside the existing agent trained using a deep Q-network (DQN) and compared their performance using the same maze. Both approaches successfully reached the treasure from all 50 available starting positions, but A\* found the shortest path in all 50 cases compared to 47 for the DQN agent. Over 100 runs from the starting position (0, 0), A\* averaged approximately 0.11 milliseconds compared to 28.42 milliseconds for DQN navigation, excluding training time. Since A\* searches the known maze directly while the DQN agent relies on repeated neural network predictions, these results reflect the specific problem and implementations tested rather than a universal advantage of one approach over the other.

Testing the new algorithm also reinforced what I'd learned in CS 320. One of my original obstacle tests passed without actually demonstrating that A\* could find a longer route around an obstacle. I revised the test to verify that behavior, which reminded me that a passing test doesn't necessarily mean I've tested the right thing.

My database enhancement builds upon the reservation system developed during my first Travlr Getaways enhancement. I expanded the database schema, developed a migration process to preserve existing information, and introduced indexes, filtering, pagination, and aggregation. I also implemented database-level validation because operations performed directly against MongoDB can bypass the application's existing validation.

Using a test database containing 10,000 simulated reservations, I demonstrated that a compound index reduced the number of documents examined when retrieving a customer's reservation history from 10,000 to 100, a reduction of 99%. Although indexes improve query efficiency, they also require additional storage and maintenance, making it important to design them around the application's actual query patterns. While my first enhancement expanded what the application could do, this enhancement focused on how reliably and efficiently the underlying database could support that functionality.

One of the most rewarding parts of the capstone was returning to projects I'd previously considered finished and recognizing how much room there was for improvement. For example, the original Travlr Getaways database seeding script deleted and recreated travel packages whenever it was executed. Although this worked for the original application, it could leave existing reservations referencing travel packages that no longer existed. I revised the seeding process to use upserts, preserving the existing trip identifiers and reservation references. This showed me how adding new functionality can introduce problems in parts of an application that previously worked correctly.

The accompanying code review examines the original applications, identifies areas for improvement, and explains my planned enhancements. The narratives document the implementation, challenges, and results of those enhancements. Together, these materials demonstrate how I've applied the knowledge and skills developed throughout my degree to improving and evaluating existing software.

Two years ago, I was learning the fundamentals of programming. I can now develop and extend full-stack applications, implement and evaluate algorithms, improve database performance, and identify potential security vulnerabilities. I'm proud of how far I've come, and there's still a great deal I want to learn. I returned to school looking for a new career, and somewhere along the way, I found something I genuinely enjoy doing.

---

## Code Review

### Milestone One — Travlr Getaways and Treasure Maze

The code review examines the original applications, identifies limitations, and explains the planned enhancements in software design and engineering, algorithms and data structures, and databases.

[Watch My Code Review on YouTube](https://youtu.be/rlkNXgiwyUQ)

---

## Software Design and Engineering

### Enhancement One — Travlr Getaways

This enhancement expands the original Travlr Getaways application by implementing a customer reservation management system. Customers can request reservations, view their booking history, and cancel pending reservations, while administrators can review, approve, or reject reservation requests.

The enhancement demonstrates full-stack software development, REST API design, authentication, role-based authorization, and secure application development.

- [Download Original Artifact](./travlr-getaways-original.zip)
- [Download Enhanced Artifact](./travlr-getaways-enhancement-one.zip)
- [Read Enhancement One Narrative](./enhancement-one-narrative.pdf)

---

## Algorithms and Data Structures

### Enhancement Two — Treasure Maze

This enhancement expands the original Treasure Maze application by implementing an A\* pathfinding algorithm and comparing its performance with the existing deep Q-network (DQN) agent. Both approaches were evaluated across all 50 available starting positions to compare their effectiveness in navigating the maze.

The enhancement demonstrates algorithm design, data structures, artificial intelligence, pathfinding, automated testing, and comparative performance analysis.

- [Download Original Artifact](./treasure-maze-original.zip)
- [Download Enhanced Artifact](./treasure-maze-enhancement-two.zip)
- [Read Enhancement Two Narrative](./enhancement-two-narrative.pdf)

---

## Databases

### Enhancement Three — Travlr Getaways

This enhancement builds upon the reservation management system developed during Enhancement One. Improvements include an expanded database schema, data migration, database-level validation, query optimization through indexing, administrative filtering and pagination, and aggregation-based reporting.

The enhancement demonstrates database design, data integrity, query performance analysis, database security, and the continued development of an existing full-stack application.

- [Download Base Artifact — Enhancement One](./travlr-getaways-enhancement-one.zip)
- [Download Enhanced Artifact](./travlr-getaways-enhancement-three.zip)
- [Read Enhancement Three Narrative](./enhancement-three-narrative.pdf)
