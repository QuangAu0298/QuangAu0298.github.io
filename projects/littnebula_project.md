---
layout: project
type: project
image: img/littnebula_logo.png
title: "The Word Cloud Research Hub, LittNebula"
date: 2026-11
published: true
labels:
  - Software Development
  - Education
  - Word Cloud
  - Literature
  - ICS 314 Final Project
summary: "A platform for students and reasearchers to analyze large bodies of literature of any genre, author, or language, and to share those findings with others"
---

![Word Cloud Stock Example](../img/essay_imgs/wordcloud_stockgraphic.jpg)

# Software Engineering Final project
In my Fall Semester in 2026 at UH Manoa, I attended the ICS 314 course, an introduction to software engineering where I learned to use the tools, management strategies, and experienced the same development pipelines used in the industry. As a programmer who has predominantly worked solo on coding projects, being able to work on the same codebase with other developers, albeit it was only one other developer, provided new insights into the benefits and hurdles real software projects faced. 

Links to the project:
* [LittNebulaApp Repository](https://github.com/littnebula/littnebulaapp)
* [LittNebulaApp Vercel Deployment](https://littnebulaapp.vercel.app/) 
* [LittNebula Organization Homepage](https://littnebula.github.io/) 


## How it started
For our Final project, Kevin Lee and I chose from the pool of available web application ideas listed on the course website after struggling to come up with a new and interesting idea on our own. Out of our top 3 choices, the Word Cloud webpage stood out as a project with a focus on good visual design and catered to a style of research that neither of us had ever delved into, which presented a fun challenge. With a background in blender and the visual arts, word clouds posed another way for me to combine my interests in art and programming with literature.

### Clouds of Words
Word Clouds are simply a graphic of words and text arranged in an atypical fashion, prioritizing design over readability. Word clouds can organize words to fit into a specific shape, pattern or as a way to represent importance by varying the relative sizes and colors of words. For our project, word clouds were intended to be a visual depiction of a word or idea’s significance within a given sample of text. So when given a chapter from a science book discussing the importance of Bees in nature, the words that appear the most would likely be “Bee”, “Honey”,  and or ”Pollinate” when excluding common words like “the”, “is”, and “and” that only serve as structure for a sentence rather than content. The Word Cloud would be generated so that these words that appear in higher frequencies in the text are bigger and brighter, to indicate their relative significance in the text. Using Word clouds, large swaths of text can be condensed into an overall impression, to show researchers what ideas are prevalent in a body of text without needing to comb over every sentence. It does not replace the need to read the text, but it does help get a decent overview and analysis of the text when used in conjunction with other methods and research tools.

---

## Initial Design 
Very early on into the development of our final project, neither Kevin or I had really worked on code with another person, so with both of us having a habit of doing our own thing, one of us needed to step up as the lead defining the core vision of the project. I took on this role less out of choice and more out of necessity because as soon as we were assigned the project topic, we had to conduct a presentation of our project, its goals, and how we planned to manage its development. Just to have something tangible, I designed and illustrated very rudimentary web page designs, in a similar fashion to how I would sketch concept art for an idea or story. 

I wanted the project to have a unique style to it, making it more memorable when compared to the web apps from other teams. The aesthetic I chose was one of astronomy and outer-space, inspired solely by the ancient Latin translation for “Cloud”, “Nebula”. With Literature being the focus of the project and ancient Latin being one of the main origins of English, it just made sense to pay some kind of homage to one of the first languages humanity still held records of. With the theme established, and a general idea of what the website was meant to do, our group became formally organized as LittNebula, building the LittNebulaApp.

---

![LittNebula Word Cloud Display](../img/essay_imgs/wordcloud_example.png)

## The Good
The style of our website was unlike any other group’s in our class and with our group being the minimum size it could be, only having 2 developers, our ability to discuss and make choices was almost immediate since a meeting could be as quick as a few text messages. Moreover, with how open ended the requirements were for producing a “minimum viable product”, our project had no shortage of potential features it could implement so whatever work load we took on, as individual developers would be easily reflected in the final app. For the first milestone in our project’s development cycle we were able to not only establish designs for our main pages, but integrate the database to the web app, allowing visitors to sign up and generate word clouds out of their given source texts. Although we were still in the early stages, we felt we were making great progress with our project.

---

## The Bad
During the second milestone, our project hit a major roadblock. Not only did I have to miss out on 4 whole days of working on the codebase due to my military obligations, but the feedback from users on the current iteration of the app was disheartening to say the least. The only positive feedback we received was in the form of platitudes for our clever name choice and aesthetic. From our user interface layout to our actual core idea, users felt that the LittNebulaApp was both clunky to use especially on mobile devices and held very little utility for their purposes. It was difficult to know that something I had put a fair deal of effort into was simply worthless to someone else, however it was also exhilarating as once again, the project posed another challenge that needed to be overcome.

---

## The Comeback
For the third and milestone, Kevin and I assigned ourselves different sectors of the codebase to work on and for this iteration, I opted to take on the most difficult part and that was making the website useful to students and researchers. From all the feedback we received the most common complaint was that the utility of a word cloud was extremely lacking. Most students did not have a need to analyze the general impression of text because they would either need to read it directly or would have simply used AI to get a far better summary. LittNebulaApp needed a way to give something to users that they could not get easily through AI or existing apps. 

![LittNebula Analystics display](../img/essay_imgs/analytics_example.png)

After deep deliberation with myself, brainstorming different variations of the word cloud implementation, and getting nowhere quickly, I decided to take a long break and played a few video games and read a few comics. It was during these breaks that the idea of a stat sheet, in similar fashion to table top and roleplaying games like Skyrim or Fallout 4 struck me as a new angle that could be applied to text. Instead of solely relying on the Word Cloud visual to provide data to users, I could simply operate on the same word frequency map that was used to generate the word cloud, and create a set of statistics or analytics that could be displayed through simple numbers or graphs and charts. With this new direction in mind, I got to work outlining and experimenting with the kinds of calculations that were possible with the word frequency map. Since this was the last milestone and very late at night, I decided to just implement every possible metric that could be relevant to some abstract literary analysis.
Using a wide variety of charts, plots, and interactive graphs, I was able to revamp both the word cloud and word cloud comparison pages.

Among the new graphs that were added, 1 was designed with a particularly important role in representing a given source text, arguably more important the word cloud, which was the Astra radar chart. “Astra” meaning star in ancient latin, the objective of this feature was to serve as an additional reduction of the source text, where all the analytics calculated from the word frequency data would be measured on a designated scale along 5 different axes or traits that would be used to define the “character” that source text. 
* Focus: a measure of the degree of disparity between the high frequency words present in the Word Cloud, indicating how well certain topics are concentrated on,
* Variety: the ratio of unique words used compared to the volume of text
* Complexity: a measure of elevated vocabulary usage in the source text, based around the character length of words present
* Sampling: the percentage of words that are encompassed by the Word Cloud compared to the total volume of words in the source text
* Mass: the volume of words in the source text compared to typical word lengths in other literature such as short articles to lengthy dissertations

![LittNebula Word Cloud Astra](../img/essay_imgs/astra_example.png)

In the comparison pages called Collections/Clusters, Word clouds can be grouped together for quick comparative analysis, showing which words are shared between clouds, how word frequencies compare for certain designated words and how does each Astra chart differ or coincide.

![LittNebula Astra Comparison](../img/essay_imgs/astra_comparisons.png)

Not only did these features bring some much needed color into the project pages, but now there was a sort of question that was posed to students and researchers viewing the LittNebulaApp for the first time: what kind of Astra will my essay or articles generate, will they change wildly from one paper to  next or will a pattern emerge?

---

## First Time Collaborator
Reflecting upon my time working with another developer for the first time, I have gained a new perspective on my style of coding and ability to collaborate. Throughout the project I definitely felt a difference in our roles, where I seemed to naturally take the lead on many design decisions and took on more work than was really necessary for the project to be complete. I have my own personal criteria for what I considered acceptable, and if my name was to be associated with LittNebula, I needed it to accurately reflect the kind of programmer I wanted to be. Regardless of the differences in our contributions, it was a great relief knowing that I could entrust different parts of the codebase to someone else and when it was time to merge our efforts, the app would just work as intended. Some minor hurdles were encountered such as our commits accidentally overriding code that the other wrote that broke the deployment, but overall there did exist a kind of synergy that arose in our dynamic, where I was the project lead and Kevin helped reign in my wild and often unrealistic ideas.

## One Step Further
With this project and experience under my resume, I can anticipate the kinds of the challenges that a real commercial project may face and can deal with them accordingly, or at least attempt to.

---

## AI Usage
No AI was used in the writing or editing of this article. All content was authored by Au Quang.