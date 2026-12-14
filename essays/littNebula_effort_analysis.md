---
layout: essay
type: essay
title: "LittNebula Effort Analysis"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Software Development
  - Education
  - Functional Programming
---

[LittNebula Team Effort Estimation and Tracking Data Table](https://docs.google.com/spreadsheets/d/1khXvByQukl3KQl1FbQFQZYc5ErXzuMwDcx1zHsAPF2Q/edit?usp=sharing)

![Broken Clock](../img/essay_imgs/broken_clock.jpg)
# Introduction
For the LittNebulaApp project development cycle, each member of LittNebula had their own methodology for estimating and tracking the work and effort they contributed to the codebase. Throughout the ICS 314 course, timed effort estimations and tracking were performed for most assignments. Honing this skill allows developers to better gauge the work required to complete certain tasks and features in a project, provides insight into their own strengths and weaknesses, and enables better time management.

---

## Effort Estimation Calculations
For the majority of time estimations made on assignments in ICS 314, I tended to severely underestimate the time to complete, often estimating a 20-minute timeframe for a task that was rife with errors and required long periods of troubleshooting that ended up around 40 to 50 minutes in duration. These issues came early on in the course due to my lack of familiarity with Bootstrap and HTML. As the assignments progressed, I was able to narrow down the gap between my estimations and actual times to be within 10 to 5 minutes, sometimes overestimating. 

For the final project estimations, the only assignment estimations I used as references were those from the Digits assignments, Experiences 49 to 54, because they involved working with the same Next.js project template used for the project. Moreover, many of the initial tasks identified for the first milestone of the LittNebula project resembled the same tasks performed in the Digits assignments. Most of the Digits assignments took around an hour, and for every task, an overestimation was made to accommodate any errors or bugs encountered, which was often the case with many tasks undertaken. Most of the tasks in Milestone 1 were expected to be completed in 1 to 2 hours of coding, not including the time it took to research and brainstorm. For non-coding time, I had decided to include the time I spent between classes thinking about ways to tackle the project issues and looking up ways that other programmers or AI would attempt to solve them, which was much more difficult to estimate because I had no real reference to base them on. 

As issues were completed and more errors began to appear, those issues became the new references for estimations in Milestones 2 and 3; however, due to the varying accuracies of my timed effort data, these estimations were heavily based on vibes. 

---

![Difficulty Meter Visual](../img/essay_imgs/difficulty_visual.jpg)
## Effort Tracking
Early on into the project, an effort was made to use a timer and to measure the duration spent on coding and non-coding; however, due to my rather sporadic coding habits, this quickly became impractical. In previous classes, I had experienced the folly of trying to power through a bug and spending excessive hours troubleshooting a fix, only to find out in the end that the solution was a simple mismatch of symbols in a condition statement. The solution was a single character change, but the effort I expended to fix it took well over 4 hours due to my exhaustion and frustration blinding my ability to recognize the real problem. Since then, I have made it a habit to take frequent breaks once I begin to notice my growing disinterest in working on code, often going to grab something to eat or watching entertaining videos on YouTube, and sometimes looking up coding tutorials on the very issue I was just working on. 

Although I have noticed considerable improvements to my code with these frequent and random breaks, they make it nearly impossible for me to keep accurate track of the time I spend on VS Code, as I often forget to turn off or resume the timer. Instead of an explicit timer, I just take notes on the times I begin to code and the times I resume. Most of my breaks fell within 30 minutes to a couple of hours, and using those estimations, I was able to get some ballpark figures for both the coding and non-coding times. For most of the code, our team opted to round our figures to hours for times exceeding an hour. In summary, the actual times are severely inaccurate, based on rough estimations for each hour spent working on a single issue or a series of issues. 

---

## Tracking AI Usage
To be completely forthright, our LittNebula team was not aware that AI usage had to be tracked separately, assuming it would be explained or accounted for inside the non-coding time estimation and tracking. After reviewing the requirements for Milestone 3 and the project effort estimation, we went back and retroactively added estimated times for our AI usage. Speaking from my own experiences, Gemini was always fast with its responses and code generation; however, I tried my utmost to ensure my own understanding of the code before inserting it into the project, often spending time on our debugging page to play around with parameters to see what they did. Just trying to learn from the AI responses was what took the most time when using AI, specifically Gemini, in my contributions to the project, and these figures are only estimations.

Although my effort estimation and tracking were rather rough, based mostly on how long I perceived I had worked, I never once found the need to use AI to make my estimations or track my time. I did not see the effectiveness of doing so, and any attempt to get an accurate response would have required me to give very detailed prompts to capture the full context, which felt like a waste of my time. The same applies to tracking my effort; since I was unaware of tools like WakaTime and Appfire, I felt the only way to get a good measure of my effort was to remember my timestamps for starting, stopping, and resuming work.

---

## Impacts on Development
In general, I did not notice any considerable positive or negative impacts on the project as a result of the time estimation and tracking logs. I did not feel any pressure to expedite or slow down my workflow unless the milestone deadlines were approaching, nor did I feel that the time estimations contributed much to the way our team assigned or scheduled work on issues. The greatest impacts on development so far have been the deadlines for milestones, feedback from other students using the webapp, the interference with assignments and exams from other classes, as well as personal obligations like my Army Reserve unit. 


![Task Hierarchies Diagram](../img/essay_imgs/task_heirarchies.png)

In terms of scheduling and assigning issues, the estimations were heavily based on my own perceptions of how difficult it would be to implement a new feature or style into the codebase, which was mostly informed by conducting cursory research on how other developers or AI would implement them, as well as what other tasks required that specific task to be done first. Time estimation was also based on that same analysis of how difficult an issue appeared to be, so it made no difference in my mind whether an issue was worked on first because of its expected duration or its level of challenge.

For meeting deadlines, the effort estimation and time tracking were not as impactful as I had initially hypothesized. In the assignments, I was able to allocate an hour or two to just working on the code, and knowing that a short timer was running definitely put pressure on me to finish quickly. For the project, because the time I had estimated was in the range of hours rather than minutes, I felt very little pressure. More importantly, I try to prioritize quality over speed when working on big projects like the LittNebulaApp, so I was more than willing to spend more time than expected to get the work done properly. With the milestone deadlines being rather generously spaced out, crunch was never really felt until the day those milestones had to be submitted.

---

# Conclusion
When reflecting on my effort estimation and tracking throughout the final project, I can see a great deal of room for improvements. Since good estimations are based on the time it took to work on similar past problems, everything depends on getting an accurate measure of time spent coding and non-coding. After looking into the tools available to developers to keep an accurate account, I would certainly employ the use of programs like WakaTime in my workflow for future projects. 

Although I am still uncertain about the utility such data has for my development habits, I can recognize that my attempt to use it in the LittNebula project was not very effective to begin with. Even if I believe the difficulty and dependency hierarchy of tasks to be done in a project are more important to consider, I can understand how other developers may be able to use these effort estimations and data to influence how the overall project gets managed. 

![Project Management Diagram](../img/essay_imgs/projectmanagementm.webp)

---

## AI Usage
Gemini was used to fix any capitalization errors, misspellings, and improper grammar. All content was authored by Au Quang.
