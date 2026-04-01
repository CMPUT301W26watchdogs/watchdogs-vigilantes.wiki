# Meeting Minutes: Project Part 2

## Table of Contents
1. [Meeting 1: Infrastructure and Requirements](#meeting-1)
2. [Meeting 2: Deliverables and Task Delegation](#meeting-2)
3. [Meeting 3: Progress Assessment](#meeting-3)
4. [Meeting 4: Progress Update](#meeting-4)
5. [Meeting 5: UI Refinements and Demo Preparation](#meeting-5)
6. [Meeting 6: User Story Reassignment and Production Goals](#meeting-6)

---

<a name="meeting-1"></a>
## Meeting 1: Infrastructure and Requirements

### Team and TA Introduction
* **Communication Channel:** Discord.
* **Server Structure:** A dedicated server will be created with specific channels for TA communication and internal development.

### Project Part 2 Requirements
* **User Stories:** Each story must be documented as an issue.
    * Required fields: Story points, risk levels, and halfway checkpoints.
* **UI Mockups:** Figma designs must be screenshotted and uploaded to the GitHub Wiki prior to development.
* **Storyboard Sequence Diagrams:** Illustrate application flow using arrows to indicate button actions and program logic.
* **Storyboard Reference Labels:** All arrows must be labeled with specific identifiers (e.g., "u0101").
* **CRC Cards:** Documentation required for at least 20 classes at this project level.
* **Wiki Management:** All deliverables must be centralized on the GitHub Wiki.

### Action Items
* **Firebase Development:** Suryansh and Chris.
* **Discord Server Setup:** Mashuki.
* **GitHub Wiki Management:** Ved.

---

<a name="meeting-2"></a>
## Meeting 2: Deliverables and Task Delegation

### Technical Deliverables
* **Product Backlog:** Extraction of User Stories using GitHub CLI and Bash/Python scripts.
* **UI Mockups:** High-fidelity documentation using Figma.
* **CRC Cards:** To be implemented using Markdown tables.
* **Storyboard:** Integration of UI mockups to demonstrate application flow.

### Task Assignments
*Note: Members are encouraged to work in pairs for interconnected tasks.*

| Task | Assigned To |
| :--- | :--- |
| UI Mockup | Suryansh |
| CRC Cards | Ved |
| Product Backlog | Thomas and Chris |

**Internal Deadline:** February 20

---

<a name="meeting-3"></a>
## Meeting 3: Progress Assessment

### Critical Observations
* **Velocity:** Progress regarding user stories and UI has been slow. 
* **Participation:** Increased active participation is required from all team members.
* **Communication:** Team members must be more proactive on Discord.
* **TA Feedback:** Priorities have shifted toward addressing the TA's feedback for Project Part 2.

---

<a name="meeting-4"></a>
## Meeting 4: Progress Update

### Status Summary
* **Current Standing:** Speed of progress has improved.
* **Backlog:** A decent volume of user stories has been covered.
* **UI Focus:** Significant work is still required regarding the UI aspect of the project.

---

<a name="meeting-5"></a>
## Meeting 5: UI Refinements and Demo Preparation

### UI and Functionality Updates
* **Input Validation:** Ensure input boxes are validated to have proper padding/margins from the screen edges.
* **Signup UI:** Develop the user interface for event signups.
* **Event Deletion:** Add a UI refresh mechanism upon deleting an event to immediately reflect the change.
* **Database Logic (Cascading Delete):** Ensure that if an organizer is deleted, all of their associated events are also deleted so they do not show up as orphaned data.
* **Image Uploads:** Implement image URL upload functionality.

### Demo Preparation (Part 4)
* **Hardware Setup:** Ensure multiple devices are ready and available for the Part 4 demo to guarantee it runs smoothly.

### Action Items
* **Team:** Check and review the updated user stories.
* **Ved:** Add the new modified user stories to the project tracker.

---

<a name="meeting-6"></a>
## Meeting 6: User Story Reassignment and Production Goals

### Team Updates
* **Roster Change:** Yang has left the group. The user stories previously assigned to him need to be immediately reassigned and taken over by remaining team members.

### Project Priorities and Goals
* **User Story Merging:** Merging completed user stories is now the top priority for the development team.
* **Production Build:** The overarching goal is to finish all remaining user stories and deliver a working production build by the end of this week.

### Action Items
* **Team:** Reassign and take ownership of Yang's pending user stories.
* **Team:** Merge Ved's "wildcards" into the main codebase ASAP.