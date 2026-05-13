# Career-Matcher

Build an AI-powered career recommendation platform called CareerGraph that uses a bipartite graph of People ↔ Jobs and graph ranking algorithms to recommend optimal careers, adjacent roles, and missing skills.
The product should feel modern, intelligent, and visually impressive — like “LinkedIn meets graph AI.”
Core Concept
Users enter:
current role
skills
years of experience
interests
desired career/job
The system:
creates a temporary “Person” node
connects the user to Job nodes using semantic similarity
runs Personalized PageRank on the graph
recommends:
best matching jobs
adjacent career paths
missing skills
recommended projects/courses
The graph is:
bipartite
weighted
dynamic
Technical Concept
Graph:
Person nodes
Job nodes
Edges:
“qualified_for”
weighted by semantic similarity
Use:
sentence embeddings for profiles/job descriptions
Personalized PageRank for ranking
graph neighborhood propagation for discovery
The recommendation engine should combine:
embedding similarity
graph connectivity
neighboring career transitions
UI/UX
The interface should be futuristic and clean.
Landing Page
Headline:
“Find Your Optimal Career Path Using Graph Intelligence”
Subheadline:
“AI-powered career recommendations using semantic embeddings and graph algorithms.”
Include:
animated graph background
glowing nodes and connections
CTA button: “Analyze My Career”
Main Experience
Left Panel — User Input
Form inputs:
Current role
Skills (tag input)
Years of experience
Interests
Desired role
Button:
“Run Career Analysis”
Center Panel — Interactive Graph Visualization
Show:
user node
nearby job nodes
weighted edges
glowing/highlighted recommended paths
Visualization style:
dark mode
neon blue/purple accents
animated force-directed graph
smooth transitions
Recommended jobs should pulse/glow.
Right Panel — AI Recommendations
Top Career Matches
Show:
role name
compatibility percentage
short explanation
Example:
ML Engineer — 84% match
Strong overlap in Python, statistics, and backend systems.
Missing Skills
Show ranked missing skills:
PyTorch
Docker
Kubernetes
MLOps
Suggested Career Path
Example:
Data Analyst → Data Scientist → ML Engineer
Adjacent Careers
Show unexpected nearby opportunities:
Analytics Engineer
AI Product Manager
Quant Analyst
Data Model
Use synthetic/mock data for demo purposes:
500 people
50 jobs
weighted person-job connections
Jobs should include:
Data Scientist
ML Engineer
Backend Engineer
MLOps Engineer
Frontend Engineer
Product Manager
AI Engineer
Analytics Engineer
Graph Algorithm Section
Include a small “How it works” section explaining:
Semantic embeddings create weighted edges
Personalized PageRank propagates relevance through the graph
Nearby job neighborhoods become recommendations
Use clean diagrams and modern AI visuals.
Design Style
Style inspiration:
Linear
Vercel
Notion AI
futuristic AI dashboards
Use:
glassmorphism cards
subtle gradients
soft glow effects
smooth animations
modern typography
The product should feel:
highly technical
intelligent
visually premium
investor-demo ready
Important
The app should prioritize:
interactive graph visualization
AI recommendation feel
modern UX
believable graph intelligence
Focus more on:
impressive user experience
graph interaction
recommendation explanations
than backend complexity.



Add a Social & Community feature to the career matcher app. This is a new section that surfaces after a skill-match score is calculated. Here is the full spec:
Trigger logic
When a user's skill overlap with another person's profile reaches 60% or above, AND that person is targeting the same job category, surface them in the Social section. Below 60% — they don't appear.
Three tabs inside the Social section

Peers — people at a similar seniority level with ≥60% skill overlap targeting the same role. The intent is community-building: shared journey, shared questions, honest conversations about whether the path is right.
Mentors — people with the same career path but 3+ years more experience, or who already hold the matched job title. Skill overlap still applies (≥60%) so the mentor is genuinely relevant, not just senior. The intent is guidance: they've done it, they can advise.
Explore — people with ≥60% overlap but targeting adjacent roles. Useful for discovering paths the user hasn't considered.

Each person card should show:

Name, current role, years of experience
A visual skill overlap indicator (e.g. a small pill row showing matched skills in one colour and missing skills in another)
Match percentage badge
A short "why this match" line (e.g. "Both targeting Data Analyst — 4 skills in common")
A Connect button that opens a short message composer (pre-filled with a contextual opener like "Hi, I noticed we're both working towards [role] — would love to connect")
For Mentors: a Request mentorship button instead, with a slightly different pre-filled message

Message composer (modal)

Pre-filled contextual opener based on match type (peer vs mentor)
Editable free-text area
Send button (can be a stub for the hackathon — just a success toast is fine)
Keep it lightweight: no full inbox needed, just the compose flow

UI/UX notes

The Social section should feel distinct from the matching panel — warmer, more human. Think community, not spreadsheet.
Empty state (no matches above 60%): show a friendly message like "Keep building your skills — matches will appear here as your profile grows"
On mobile, stack the tabs vertically
Animate cards in on tab switch (subtle fade + slide up)

Data assumptions for the hackathon
Hardcode a set of 12–15 sample profiles with varied skills, seniority levels, and target roles. The matching logic should run client-side against these. No backend or auth required.
What NOT to build

No real messaging infrastructure
No user accounts or persistent data
No notifications

The goal is to demonstrate the concept end-to-end: match → discover community → reach out. Keep the send action as a stub with a success state.

