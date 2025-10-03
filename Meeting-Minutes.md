> **Title is the date** <br>
**Atendance:** <people’s names> <br>
**Absent:** <people’s names> <br>
**Note taker:** <rotate person> <br>
**Notes:** <bullet points> <br>
**Action items:** <bullet points on what you will do, ideally linked to issues>


# Friday, September 19th, 2025

**Atendance**  
Ovyia,Nao, Cristina, Mid, Jackson, Lawrence, Boudour, Brandon, Constance, Julia, Renaud (stakeholder), Paulina (stakeholder)

**Absent**  
No one 

**Note taker(s)**  
Constance & Brandon 

**Notes**  
- Want an alternative website that can be personalized instead of using Leetcode
    - Want to keep features from Leetcode like runtime tracking
    - Must be secured
    - Must be sustainable for future SCS events
    - AlgoTime and Competitions on 1 website
- AlgoTime is a time to reunite with students once per week to practice Leetcode
    - Meant to practice for Interviews and Competitions
    - Right now, hosted in person and questions shared on Discord
- Want to use this for competitions as well
    - Competitions are Leetcode style questions
    - Announcements pop-up 
- Core features
    - “Lock” questions behind a riddle
        - Support multiple types of files -> image, audio, file download
        - Examples : where is Waldo, what’s this song, etc. (Always text input)
    - Spam-safety (custom cooldown before answering the same question many times)
    - Option to make text input case insensitive
    - Object-Oriented questions
        - Ex: write a function that returns a deep-copy of a graph
        - Our judging system must be able to accept custom class as a return value, and evaluate it based on the actual data (not just stdout)
    - Admins should be able to upload questions using JSON
        - Stakeholders are not tied to JSON, but it should be serializable and easy to use.
- “Nice to have” features
    - Embedded links (like Notion or Twitter)
    - Community features like Leaderboards (might become core in the future)
    - Announcements pop-up in real-time

**Action items**  
- Riddles will be sent after the first competition (to avoid any leaks), so after October 11th
- They agreed to have a different name to AlgoTime. We’ll send ideas so that Alex can see it
> Update : The name was determined to be **Thinkly**
- Research on the choice of the judging tool, it needs to actually check the graph 

# Wednesday, September 24th, 2025
**Attendance**
Midhurshaan, Julia, Nao, Jackson, Boudour, Constance, Julia, Jackson, Cristina, Lawrence , Renaud(Stakeholder), 

**Absent**
Brandon

**Note Taker(s)**
Constance, Oviya

**Notes**
- Went over general features and discussed those that were relevant
- Verified List done by Tina
- Separateed action items for next week 

**Action Items**
- Figma Mockups - Boudour, Julia, Midhurshaan 
- Setting up Pipelines - Nao 
- Architecture - Constance
- User Stories - Cristina, Jackson
- Personas - Oviya 



# Wednesday, October 1st, 2025

**Attendance**
Midhurshaan, Julia, Nao, Jackson, Boudour, Constance, Julia, Jackson, Renaud(Stakeholder), Alex(Stakeholder)

**Absent**
Brandon, Cristina, Lawrence 

**Note Taker(s)**
Oviya 

**Notes**
Constance worked on Architecture 

- Overview of Figma Mockups till now and our questions 
    - Do we want 2 separate accounts? 
      No, one account for AlgoTime and Competitions.
    - Do we want a calendar feature? 
      Yes, Could be interesting having it on the top banner 

- Possible Features 
    - We should display a leaderboards while coding
    - We should not use memory usage while calculating the scores
    - Use number of attempts and time to determine the scores
    - Stakeholder said to refer to Kattis website to get an idea of scoreboard and other possible features 
    - On main page we should have a live view of the leaderboard - under the header and description 
    - Have a setting to freeze/hide the leaderboard during the last 30 minutes, or when chosen. Essentially, delay the reveal of winners. 
    - Two types of competition time setting.(Between both types prioritize fixed time competitions)
    1. Attempt the task within a timeframe given a specific amount of time. <br>
    _Ex: Competition available from 9-5, you have 2 hours to complete as many challenges as possible_
    2. Competition is available for a fixed amount of time, and the best score wins. 
    - Currently:  Everyone is in one room and they all start at the same time


- Infrastructure
    - They do not already have servers
    - Max number of people in a competition is 100
    - Monthly Budget is 50$
    - Prefer cloud based
    - Prefer to not school for server

**Action Items**
- Meeting 4th of October, to go over features and determine story points with the team ->Finish user stories by then
- Meeting with stakeholder next Tuesday, Oct 8th at 8pm to finalize features 
- Send Alex list of features on the 6th 

