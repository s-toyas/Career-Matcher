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
100 people
20 jobs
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
