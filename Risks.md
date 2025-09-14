> Describe in bullet points or max one paragraph the most significant risk to the project. Conclude this discussion with how you have attacked this risk first (link to code or stories to provide concrete evidence)


1. ### Infrastructure complexity 
- (hosting, scaling, and maintaining an online judge system is challenging) 
- Mitigation: Start with existing open-source judging tools (e.g., Sphere Engine, DomJudge backend), then customize UI and workflows for AlgoTime. Possibly look into using containers to run the code

2. ### Adoption risk
- Students may default to familiar platforms like LeetCode. 
- Mitigation:Incorporate unique Concordia-only features (class tags, timed leaderboard, social/chat features) and integrate promotion directly into SCS workshops.

3. ### Engagement drop-off
- Attendance could still decline mid-semester. 
- Mitigation: Gamify workshops with badges, leaderboard events, and social incentives.

4. ### Multi-language environment support 
- May cause runtime and environment management issues. 
- Mitigation: Use containerized environments for each supported language, with clear fallback options if one environment becomes unstable.
