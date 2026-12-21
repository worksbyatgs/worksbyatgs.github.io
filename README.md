# My life as a programmer

> I go by Annie. Pleased to make your acquaintance. I am a technician, software engineer, and an aspiring electrical engineer. I always had a knack for engineering; I really can't tell anyone where that inspiration derives from. Throughout my career, though, I aspire to create something revolutionary and teach those in my world how to self-actualize; a mentee mentoring the mentor—that’s part of the person I want to be—simply because learning is a fleeting experience. My core traits are compassion, curiosity, and critical thinking. These guiding values inspire me to magnify women's roles within the STEM culture as I find my place in a reputable company. On slower days, you can find me at my most introspective, reflecting, learning, and gracefully refining my approach to both work and life. The world constantly needs innovation, and I embark on a lifelong journey to improve it. This journey is like a giant mountain that I must climb; I remain motivated—scaling, spiraling—because of the incredible experience that awaits me at the top—the view of what I accomplished and the lessons I can share with others.

*Now, I present to you...*

## Bambam: Line of Sight

- **Engine & Stack:** Unreal Engine (`*.Build.cs` module setup), C++ / Blueprints, Node.js, Express, MongoDB
- **Narratives and Code Review:** (hosted on YouTube)

---

### Executive Summary

Over the course of this project, I designed, implemented, and iterated on an Unreal Engine game backed by a custom REST API.

[Click me to view my original artifact](https://github.com/worksbyatgs/GAM207-/tree/FinalBranch)

[ Now click me to view my code review ](https://youtu.be/yTCHrHayBB4)

View my narratives below:
- [Enhancement Two (Word Document)](./3-2%20Milestone%20Two%20-%20Gibson%20-%20CAPSTONE.docx)
- [Enhancement Three (Word Document)](./4-2%20Milestone%20Three%20-%20Gibson%20-%20CAPSTONE.docx)
- [Enhancement Four (Word Document)](./5-2%20Milestone%20Four%20-%20Gibson%20-%20CAPSTONE.docx)

[ Finally, click me to view my final enhanced artifact ](https://github.com/worksbyatgs/GAM207-/tree/main)


#### Core Technical Accomplishments

- **Engine & Gameplay Systems:** Built and refined core mechanics (including line-of-sight/visibility logic and player feedback loops), organizing C++ modules and dependencies so gameplay code stays decoupled from transport details.
- **Full-Stack Backend Integration:** Implemented a Node.js/Express pipeline wired through MongoDB Compass to persist progression and leaderboard data through endpoints such as `score.js`.
- **Iterative Debugging & Tooling:** Diagnosed build, dependency, and payload mismatches directly in the terminal and editor logs, shortening the loop between schema changes and in-engine verification. 

#### Programmer Aspects Reflecting Bambam: Line of Sight
##### Defensive Engineering & Sustainability

- **Boundary Validation:** I regarded all HTTP responses and external inputs as untrusted—guarding against malformed JSON before local player state is mutated.
- **Failure Mode Handling:** I designed a schema supporting downtime so gameplay remains responsive rather than stalling or crashing.
- **Configurations:** I kept environment-specific endpoints and credentials out of gameplay logic to reduce accidental exposure.
- **Compute & Query Discipline:** I audited frame-time hotspots in Unreal alongside database read/write patterns, avoiding redundant actions and accounting for payload.
- **Green Engineering:** I approached optimization not only as a frame-rate target, but as a practical way to reduce unnecessary CPU, GPU, and server-idle power draw. This reflects my compassion trait.

#### Challenges & Growth Areas

- **Fully Automated Cross-Boundary Synchronization:** Maintainin/g Express/MongoDB schemas in lockstep required stricter contract checks than single-process prototyping.

#### Next Milestones

- Add schema validation, rate limiting, and structured error codes on the score and progression API.

Thanks for reading!
