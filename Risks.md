> Describe in bullet points or max one paragraph the most significant risk to the project. Conclude this discussion with how you have attacked this risk first (link to code or stories to provide concrete evidence)


1. ### Infrastructure complexity 
- (hosting, scaling, Performance and maintaining an online judge system is challenging) 
- Mitigation: Start with existing open-source judging tools (e.g., Sphere Engine, DomJudge backend), then customize UI and workflows for AlgoTime. Possibly look into using containers to run the code. Start with a small instance to run DomJudge and expand to a bigger or more instances if needed.

2. ### Adoption risk
- Students may default to familiar platforms like LeetCode. 
- Mitigation:Incorporate unique Concordia-only features (class tags, timed leaderboard, social/chat features) and integrate promotion directly into SCS workshops.

3. ### Engagement drop-off
- Attendance could still decline mid-semester. 
- Mitigation: Gamify workshops with badges, leaderboard events, and social incentives.

4. ### Multi-language environment support 
- May cause runtime and environment management issues. 
- Mitigation: Use containerized environments for each supported language, with clear fallback options if one environment becomes unstable.

5. ### Security Risk
- Haing questions leak before competition or participant data leaks
- Mitigation: Storing participant data requires encryption, authentication, and safe handling of student submissions.

6. ### Complexity Risk
- We have a lot of different features (scoring system, admin tools, chats, scoreboards, in-browser IDE, ect.)
- Mitigation: Prioritizing the most imporant features, organizing a planning poker to define the size of each issue and creating a realistic schedule.