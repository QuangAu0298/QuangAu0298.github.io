---
layout: essay
type: essay
title: "The Magic of Engineering Software"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Software Development
  - Education
  - Functional Programming
  - Open source Management
  - Agile Project Management
---

![Wizard using Magic](../img/essay_imgs/wizard_magic_glow.jpg)
# Sorcery and Magic, a Fantasy made Real
In many contemporary depictions of magic and sorcery, the ability to wield magic is a skill that requires years of intensive study, where scholars practice and engrave various complex glyphs and symbols into mediums where a form of life energy called mana is channeled through those glyphs to produce fantastical results. In the real world, such magic has yet to be recognized formally as mystical and instead falls under the sciences, where students attend colleges for years to learn the skills and knowledge required to work with intricately designed circuit boards, metals engraved into complex patterns, that are activated with electrical currents, the same energy that drives the heartbeats of most life on Earth. 

For as long as I could remember being cognizant of my own limitations, I had always regarded computers and most electrical technologies as magic, something simply beyond my understanding. It was only in my first year of community college that I was able to glean behind what I thought was an insurmountable veil, discover my aptitude for coding, and begin my pursuit of software development. In a single semester, I had gone from someone who was dreading the next ICS 101 class Zoom call to switching my major from carpentry to computer science. For a brief year or two, I had felt as if my understanding of coding was complete, as evidenced by my high grades in the lower ICS courses, but the more I learned about what it took to create the machines and algorithms that drive our modern world, the more I realized how little I actually understood. I now find myself back at the start of this journey, viewing software and technology as miraculous wonders just shy of my reach, but not entirely impossible. 

The ICS 314 course offered at UH Mānoa explores various aspects of software development through assignments that place students into the shoes of professional developers and experience the tools and techniques employed in their line of work. 

--- 

![Magic Scroll Activation](../img/essay_imgs/magic_scroll.jpg)
## Leveraging the power of Scrolls
One such technique, which is pervasive throughout the study of computer programming, focuses on the reuse and recycling of code written by other developers, designed for different purposes and easily integrated into any other project. From theoretical algorithms to working lines of code, recycling the work of those who came before is the cornerstone of how computer science, and indeed any science really, is improved. In the more fantastical worlds of magic, a common element that authors use with mages is the existence of magic scrolls and how they function. Inscribed with a specific glyph or series of glyphs to produce a specific effect, anyone, mage or otherwise, can perform some procedure to activate those scrolls when needed. Most importantly, one does not need to understand the underlying magic in order to use a scroll properly. This sort of magic, designed to be replicated and reused, is reminiscent of the functions found in imported modules and shared libraries that much modern software relies upon. 

This programming paradigm is described as [functional programming](https://en.wikipedia.org/wiki/Functional_programming), where developers construct software in terms of functions that take an input and produce a desired output, rather than defining every step needed to get from that same input to the final output, which is described as imperative programming. The greatest benefit of functional programming is its resistance to bugs and ease of testing, where developers have fewer chances of introducing new errors should they fail to verify the correctness of each new step they add, which is often the case. For example, designing a "for" loop to calculate the summation of values in a given set introduces potential errors in how each iteration is incremented, the conditions that terminate the loop, the current state of the data being mutated after each iteration, and how that data is accessed. Any developer is prone to making mistakes, so being able to entrust a basic procedure like iterating over a set of values to a single function removes the possibility of introducing those kinds of bugs. The only difficulty left rests in finding the right configuration and chain of functions that will produce a desired outcome.

---

![Wizard Coven](../img/essay_imgs/wizard_coven.jpg)
## A Free and Open Wizard Coven (open source software development)
Knowledge is power and power is valuable, so more often than not, knowledge is restricted to those with the means to access it, by wealth or influence. In most fantasy stories, magic is learned at institutions with expensive tuition, but anyone with the passion to learn and access to common spell tomes can become proficient in the arcane arts. For programming, the internet is effectively an all-purpose tome or encyclopedia, where anyone can write down their ideas and read those of others. Most of that information is either useless or irrelevant, so searching for the right chapters is a prerequisite for any serious scholar.

Wizards often coalesce into covens to share and build upon each other's knowledge or collaborate on expeditions. An equivalent gathering for programmers and computer science students can be seen in GitHub, a free and open platform for anyone aspiring to work in software, learning from industry professionals and experiencing the workflows that are present in real production.

---

![Final Fantasy 14 Red Mage](../img/essay_imgs/ff14_red_mage.jpg)
## The makings of a Red Mage (Agile Project Management)
In the world-renowned Final Fantasy franchise, magic and practitioners of the arcane arts are classified under three major styles: Black, White, and Red. Red mages are characterized by their utility and flexibility in combat, taking on the roles and responsibilities that are usually designated to the more specialized White and Black mages. The versatile nature of a Red mage's play style makes them essential for expeditions that are rife with encounters against enemies of unknown specialties and responding to how team members react to ensure either fewer people die or the mission is accomplished. In software development, projects will inevitably face similar unknown challenges and need a degree of flexibility to shift focus and adapt to new conditions, like a changing market or user base, to prevent becoming abandonware. This principle has been classified as  [Agile Project Management](https://www.apm.org.uk/resources/find-a-resource/agile-project-management/) where, similar to the Red mages, developers are able to adapt to the issues and feedback that arise, shifting gears in some aspects of the codebase to produce a more effective product.

Where this analogy breaks down is in the details of how Red mages and agile developers go about accomplishing this. In Agile project management, an emphasis is placed on iterative processes, such as meetings at regular intervals, tackling simpler sub-issues that contribute to the overall goal, or documenting feedback from testing results. Finding ways to divide the overall workload into smaller chunks that can be solved with the same or similar workflows throughout the lifetime of the project provides development teams of any size, a degree of structure that promotes greater productivity.

Reflecting on my own experience, the methodology utilized by my team at [LittNebula](https://littnebula.github.io/) was one that focused on the current issues and obstacles impeding the project’s progress. Tasks were identified, organized by their priority and estimated time to complete, and assigned to team members. After every high-value task or set of smaller tasks was completed, a meeting was held to brief all members on the current status of the project, with discussions on what was learned guiding the next steps of the team. This procedure repeated for all tasks designated for each phase of development, with the entire development cycle of the project divided into 3 phases called milestones. The initial direction and planning for the project were greatly impacted by the feedback provided by users of the second milestone, so much so that in the final phase, an entirely separate feature set was created inspired by that new direction. This kind of shift in design was only successful because the developers at LittNebula were able to tackle each section of the improved features in small increments, reflecting on what worked and what didn’t until a clear vision was established. 

---

![Wizard Scrying On Crystal Orb](../img/essay_imgs/wizard_orb.jpg)
## The Magic of Engineering Software
In reflecting over my time experiencing software engineering and working with a fellow programmer for the first time on an actual product, I feel both apprehension and assurance. In many ways, software development was easier than I had expected, where great efficiencies were made through the use of templates, libraries, and platforms that can be entrusted to take care of the more basic aspects of a project, such as hosting a database through [prisma postgres](https://www.prisma.io/postgres), using [Nextjs](https://nextjs.org/) as the framework to organize the codebase, and working simultaneously with others on that same codebase through GitHub. At the same time, I still feel uneasy about using frameworks like Bootstrap that have an expansive set of components to use, and debugging error codes from development libraries like Playwright, a resource for the automated testing of software. For more difficult problems, I found myself relying on AI to diagnose and provide solutions.

The ICS 314 course was described as more of an introductory class, so after completing the curriculum, I still feel that there is a great deal to learn before I can confidently contribute to a real-world project, working on the same code as industry veterans. Most of the topics I’ve learned thus far were manageable, so I know that it's not impossible. Interestingly, after experiencing what it takes to design a website layout, I find myself trying to reverse engineer some of my frequently visited websites like YouTube, Newgrounds, ArtStation, and Blender, imagining how I would implement the same button style or content display style in my Bootstrap and Next.js. It was never something I had really thought about until after the class, and with this new background knowledge, I’m all the more impressed at how developers could make these sites so performant and reliable.

That level of skill feels so far out of my reach that it’s practically magic, but those same developers that have my admiration had to start somewhere too, likely where I am right now, struggling in school to learn algorithms and churning out essays. Simply recognizing that is enough to give me the strength to keep trudging on.


---

## AI Usage
Gemini was used to fix any capitalization errors, misspellings, and improper grammar. All content was authored by Au Quang.
