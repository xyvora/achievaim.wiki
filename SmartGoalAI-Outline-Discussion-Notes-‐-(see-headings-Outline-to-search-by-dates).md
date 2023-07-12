# Project Notes - 06/29/2023:
Standard small team plan:
- Project Initiation:
  - Define project scope, goals, and objectives collaboratively.
  - Conduct initial feasibility analysis and discuss resource constraints.
  - Identify roles and responsibilities within the small team.

- Requirements Gathering:
  - Collaborate closely to elicit and document requirements.
  - Conduct interviews or meetings with stakeholders to gather necessary information.
  - Prioritize requirements based on their importance and feasibility within the team's capacity.

- System Design:
  - Collaboratively create a high-level architectural design of the system.
  - Identify key components and define their responsibilities.
  - Discuss and agree upon the user interface and user experience (UI/UX) design.
  - Define the data model and database structure together.

- Development:
  - Collaborate on implementing the software based on the design specifications.
  - Divide tasks and modules between team members based on their skills and expertise.
  - Regularly review each other's code for quality and consistency.
  - Utilize version control systems to manage collaborative development.

- Testing:
  - Backend:
    - Use Pytest for testing.
  - Front end:
    - Use Jest for unit testing.
    - Use Playwright for end-to-end testing.
  - Collaboratively develop a testing strategy.
  - Conduct unit testing on individual components developed by each team member.
  - Perform integration testing to ensure the proper functioning of combined modules.
  - Collaborate on system testing to validate the software as a whole.
  - Provide each other with feedback and support during testing.

- Deployment:
  - Collaborate on preparing the software for deployment.
  - Discuss and agree on the deployment process and setup requirements.
  - Collaboratively create installation packages or deployment scripts.
  - Collaborate on the configuration and setup steps.

- Finance:
  - Consider ad-supported for free or free with limitations.
  - Limitations can be related to the goal amount, etc.
  - Consider using LLamma GPT for the free tier and GPT for the paid tier.
  - Host the software on Digital Ocean.

- Maintenance and Support:
  - Share responsibility for monitoring the software's performance and addressing issues.
  - Provide support and troubleshooting assistance to end users collaboratively.
  - Collaborate on regular updates and maintenance tasks, such as bug fixes and enhancements.
  - Discuss and agree on the priority of maintenance tasks and allocate resources accordingly.

- Project Management:
  - Collaborate closely on project management activities.
  - Create a shared project schedule and track progress together.
  - Regularly communicate and provide updates to ensure alignment.
  - Collaboratively make decisions and adapt the plan as needed.

- Documentation:
  - Collaboratively document the software requirements, design, and technical specifications.
  - Share the responsibility of creating user manuals and guides.
  - Maintain a shared knowledge base or documentation repository.

- Continuous Improvement:
  - Conduct regular retrospectives as a team to identify areas for improvement.
  - Collaborate on implementing changes to enhance the development process.
  - Share learning resources and insights with each other.
  - Stay updated with emerging technologies and industry trends together.

# Project Notes - 07/03/2023:
- Build in public to engage the public in joining the development.
- Build in public.
- Login page.
- Protection of the routes to the backend.
- Application of tokens JWT.
- Release date: 17th.
- Users can use the app locally.
- Do a release and provide instructions for local usage.
- Build the ability to login locally.
- Update the font color and remove the setting.
- Add a link to the dropdown menu.
- Add a link back to the app when a calendar event is created.

# Project Notes - 07/06/2023
- Updated Navigation Bar to icons. 
- Added a login screen with options to reset passwords and sign up.
- Made significant changes and lost some updates and design changes.
- Modified day selection using toggle selection instead of circle checkbox method.
- Need to find best practices for committing.

Discussion:
- Review Docker pull request review for the frontend Docker file.

Roadmap:
- After a user signs up or logs in, the login row will disappear.
- The user's avatar will appear after login.
- Decide whether it should be a single web app or a multipage experience.
- Add an accept button to set a goal.
- Show active, completed, or archived goals in a card format.
- Enable goal editing by double-clicking the associated card.
- Create auto-post to Google Calendar and Outlook with OAuth2 integration.
- Generate badge icons for awards.
- Add a prerequisite to understand user motivations for tailored suggestions.
- Allow goals to be broken down into smaller subunits.

To-Do:
- Give email input field an ID and reference the ID.
- Specify grid layout.
- Research Angular, React, Vue.js, Next.js, and TypeScript.
- Build at least two pages.
- Implement sharing to calendar.
- Set up Gmail account.
- Integrate Firebase OAuth2.
- Set up Digital Ocean MongoDB Atlas.
- Include password reset feature.
- Build login, dashboard, and profile pages.
- Work on integration.

Tasks:
- Ben: Determine which framework to use and how to convert current files.
- Paul: Complete the backend by the 9th.
- Coley: Research frontends.

Next meeting is on the 13th at 7:30 PM.

Next:

# 07/11/2023

Up Next discussion:

App/Repo name change:
 "AchievAIm"
Achievaim

Ask to move discussions from Discord to Discussions potentially or could we add https://discord.com/application-directory/761269120691470357 to the Discord conversation?

# Introduction and Welcome
- Overview of changes and problem to solutions that were fixed 

# Changes and updates since we last met:
- Org./Business name: **Xyvora** (Zai-vor-uh: /'zaɪ vɔː ə/)
- App Name/Repo Name:  **AchievAIm** - achievaim

# Revisit Product Vision and User Persona
- Discuss the overarching vision for the product.
- Review the defined user persona(s) and discuss whether the product still aligns with their needs and expectations.

## Path
### Define Your Target Audience
Identify a specific group, your **Minimum Viable Segment**, who have similar needs or problems that your product or service is intended for.

#### Minimal Viable Segment elaboration 
Startup Founders and Teams: Startups are always looking for efficient ways to set and track goals, especially in their early stages when they are attempting to validate their ideas and grow rapidly. This segment is often open to trying new technologies and methods.

Freelance Project Managers and Consultants: This segment often works with multiple clients and projects simultaneously. They could greatly benefit from a tool that helps them manage their tasks, deadlines, and progress effectively.

Education Sector - Teachers and Academic Coordinators: Educators could use this tool to set academic goals, track progress, and manage assignment deadlines for their students.

Nonprofit Organizations: Nonprofits often work on multiple initiatives and projects with limited resources. A tool like this can help them set, track, and achieve their goals more efficiently.

Remote Teams: As the world is moving more towards remote work, this segment could benefit significantly from this tool. It can help teams set clear goals, track progress, and ensure everyone is aligned, despite being geographically dispersed.

Career Coaches and Trainers: These professionals could use the tool to help their clients set and achieve their career goals. This tool would also be valuable for tracking progress over time.

Small to Midsize Businesses (SMBs) in a High-Growth Phase: This segment is often looking for ways to improve productivity and efficiency as they scale. The number of projects they manage simultaneously can be overwhelming, and clear goal setting becomes vital to maintain the growth trajectory. They might lack the resources to invest in expensive project management software and could benefit from an affordable SaaS solution that can help them streamline their project planning and execution.

The reason to focus on SMBs as an MVS is because:

They are often more flexible and willing to try new solutions compared to large enterprises.

The decision-making process tends to be quicker in smaller organizations, so the sales cycle may be shorter.

If the product can satisfy the needs of SMBs, it can potentially scale up to cater to larger businesses, expanding the market size over time

### Identify Unmet Needs or Problems
Recognize the needs or problems of your target audience that are not currently addressed by existing products or services.

### Develop a Solution
Design a product or service that provides key benefits to address these unmet needs or problems, ideally solving an "unworkable problem" causing significant issues for your target audience.

### Understand the Urgency
Recognize the urgency of the problem your product or service is solving, which could be due to market shifts or immediate pain or inconvenience for your target audience.

### Create a Whole Product
Realize that your product may not be the complete solution a customer needs and consider what other products, services, or infrastructure are necessary for your product to be useful.

### Ensure Defensibility
Ensure your product has unique features or aspects that competitors cannot easily replicate, such as a unique technology, a network effect, or proprietary data.

### Identify Discontinuities
Spot significant market changes or disruptions that could create opportunities for your product, such as a shift from analog to digital, a change in regulations, or a new technology trend.

### Develop a Value Proposition
Formulate a value proposition that clearly communicates how your product addresses a blatant and critical need, offers a breakthrough, and is unlike existing alternatives.

### Evaluate Your Value Proposition
Regularly assess your value proposition to ensure it remains compelling and relevant to your target audience, involving feedback from your target audience and making necessary adjustments.

## Unworkable Goal
Lack of Affordable Robotics Toys for Children in South Africa: The speaker mentions a startup that creates low-cost robotics toys for children in South Africa. The problem is unworkable because without access to affordable educational toys, children from low-income families may miss out on opportunities to learn about and engage with technology from a young age. The solution offered by the startup is to produce affordable robotics toys that are accessible to children from all income levels.

Remember, an "unworkable" problem is one that causes significant issues or unrest and is not being adequately addressed by existing solutions.

A hypothetical "unworkable" problem and its solution in the context of a SaaS (Software as a Service) application that integrates with Google and Outlook Calendar and uses GPT-4 for goal tracking and setting SMART (Specific, Measurable, Achievable, Relevant, Time-bound) goals.

### Unworkable Problem
Many professionals and students struggle with setting, tracking, and achieving their goals. They often use multiple platforms to manage their tasks, appointments, and goals, leading to disorganization and inefficiency. Existing solutions may not offer seamless integration with commonly used calendar applications like Google and Outlook, making it difficult for users to synchronize their goals and tasks with their schedules. Furthermore, these solutions may not use advanced AI like GPT-4 to provide personalized goal recommendations and progress tracking.

### Solution
A SaaS application that uses GPT-4 to help users set SMART goals and track their progress. This application would integrate with Google and Outlook Calendar, allowing users to synchronize their goals and tasks with their schedules. Here's how it could work:

#### SMART Goal Setting
The application uses GPT-4 to help users set SMART goals. Users input their general goals, and the AI suggests ways to make these goals more specific, measurable, achievable, relevant, and time-bound.

#### Goal Tracking
The application tracks the user's progress towards their goals. GPT-4 could analyze the user's input on their progress and provide feedback and suggestions for improvement.

#### Calendar Integration
The application integrates with Google and Outlook Calendar. This allows users to schedule time to work on their goals and see their goal-related tasks alongside their other appointments.

#### Personalized Recommendations
Using GPT-4, the application could analyze the user's past behavior and provide personalized recommendations for goal setting and achievement strategies.

#### Progress Reports
The application generates progress reports using GPT-4. These reports could provide insights into the user's progress and suggest strategies for improvement.

## Biggest pain points:
The biggest pain points that the product is addressing could be:

- Disorganization and Inefficiency: Users may be using multiple platforms to manage their tasks, appointments, and goals, leading to disorganization and inefficiency. Switching between different platforms can be time-consuming and can lead to missed tasks or goals.

- Lack of Integration with Commonly Used Calendar Applications: Existing solutions may not offer seamless integration with commonly used calendar applications like Google and Outlook. This makes it difficult for users to synchronize their goals and tasks with their schedules, which can lead to missed deadlines or overlooked tasks.

- Ineffective Goal Setting and Tracking: Many people struggle with setting effective goals and tracking their progress. Without clear, measurable, and achievable goals, users may find it difficult to make progress or stay motivated.

- Lack of Personalization: Existing solutions may not provide personalized goal recommendations and progress tracking. This can make the process of setting and achieving goals less effective, as the strategies and methods may not be tailored to the user's specific needs and circumstances.

## Creating a Minimum Viable Product (MVP)
Creating a Minimum Viable Product (MVP) involves focusing on the most essential features that solve the core problem for your users. For the SaaS application that integrates with Google and Outlook Calendar and uses GPT-4 for goal tracking and setting SMART goals, the most valuable features for an MVP could be:

- SMART Goal Setting: This is the core functionality of the application. Users should be able to input their general goals, and the application should help them refine these into SMART goals. This feature directly addresses the problem of ineffective goal setting.

- Basic Goal Tracking: Users should be able to track their progress towards their goals within the application. This could be as simple as allowing users to mark tasks as complete or incomplete and providing a visual representation of their progress.

- Calendar Integration: The MVP should integrate with at least one commonly used calendar application (Google or Outlook). This feature is essential for allowing users to synchronize their goals and tasks with their schedules.

- Personalized Recommendations: Even in an MVP, some level of personalization could be valuable. This could be as simple as providing goal setting and achievement strategies based on the user's inputted goals and progress.

Remember, an MVP is not about creating a product with minimal features, but rather about building a product with enough features to attract early-adopter customers and validate the product idea early in the product development cycle. The goal is to learn about the product's most essential features and how they are received by users, and then iterate and improve based on feedback.

# Identify Goals for Product Design
- Based on the product vision and design best practices, define clear and specific goals for product design.
- Discuss what success looks like for each goal.

# Break Down Goals into Tasks
- Break down the goals into specific, actionable tasks.

# Summarize and Identify Next Steps
- Summarize the key points of the meeting.
- Clarify the next steps for all team members.

# Scheduling of Next Meeting
- Decide on the date and time for the next meeting.
- Share what the main focus of the next meeting will be.