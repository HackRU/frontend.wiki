

## Shortcomings and Concerns
We are well-aware of several cosmetic and functional issues with the current state of the front-end.  We are sorry that the UX is not the best that it _could have been_; throughout this project our team has expressed a desire to completely redesign the front-end to have UI components that are more clear, clean, and concise.  However, the primary duties I defined when we first signed onto this project for Fall 2018 did not include implementing new features and improving the existing design.  I take full responsibility for this decision, and I elaborate on the process here.

Most of our responsibilities fell under putting out fires, code restructure, integrating the Fall 2018 designs, and then implementing any immediately needed changes to the current design.  We aim to pass on the torch of establishing a better design and style to the Spring 2019 team, in which I personally have high hopes.  With the support of a more manageable code base, continuous integration with testing, and accessible documentation, the expectations for next semester will be higher.  To this end, I believe we were successful in digging front-end out of its technical debt.

This page serves to elaborate on the "how we got here" aspect of the front-end, and I hope that it can provide some perspective for the next Project Lead and anyone else who wants to work on a front-end for [LCS](https://github.com/HackRU/lcs).  For now, we appreciate your feedback.  Every week we work on [issues](https://github.com/HackRU/frontend/issues), most of them cosmetic.  Feel free to open new issues if you have any constructive feedback. (something other than "this website is 💩" please!) 

## Previously On HackRU...
So why didn't we start from the design perspective?

Let us first rewind to late December/early January 2018.  At this time, the people working on the front-end were in a very difficult spot.  Many of the teams were short on available coders, leaving less manpower for a steady number of ongoing projects.  What didn't help was the fact that the RND team was also busied with a separate deadline for a separate event. (which ended up serving as the LCS test battle-ground, so to speak)  

The result of all this was that much of the React written for the front-end ended up being written by people who were not experts in React or in JavaScript in general. However, everything still worked smoothly, so to speak: 
![oldhackru](https://user-images.githubusercontent.com/14167519/43817207-3d08e914-9aa6-11e8-9fca-ac3e7640ca85.PNG)

Let us fast forward to immediately after HackRU Spring 2018 in April.  At this stage, the front-end was functional and pretty responsive.  It was also theme-consistent, which was nice.  But behind this part of the website was a literal code monster, which you can view [here](https://github.com/HackRU/frontend/blob/master/src/not_in_use/UserForm_o.js).  This file, which according to Github, has over 1000 lines, was the result of many injections and code folds.  

### Is this blame?

Absolutely not.  This problem occurs even in single-developer side projects.  When deadlines strike and resources are choked, the decision falls between hacking together a deliverable or not delivering at all.  In an actual company we'd be tackling this at a higher level by negotiating better deadlines and implementing a scheme such as PR<sup>2</sup> or TDD.  In my limited view, to expect such out of an undergraduate-level team of volunteers seems like a mismanagement of expectations.

## Managing Technical Debt
After researching and discussing many of these issues with previous code owners, most of the underlying problems came from:
* Unorganized code 
* An inadequate understanding of React
* MLH Logins (a whole separate issue)
* Lack of style discipline

A more succinct way to describe the state of affairs was essentially *technical debt* - in exchange for a quick and functional deliverable, a large load of work was deferred to those who would take over at a later time.

Fast forward to the last week of June 2018.  With the August 4/August 5 live-date, I had 5.5 weeks to work with.  The team would be on-boarded in a week, so that left them 4.5 weeks.  We put together a laundry list of things that we absolutely, absolutely, had to do, and another list of things that we absolutely have to do.

Absolutely Had To Do:
 * Understand just what was going on and what each component's responsibilities were
 * Refactor the code to have a structure where the components weren't responsible for state manipulation or logic - e.g. incorporate Redux so that the UX and the state could be tackled separately
 * Get rid of using MLH Logins, since there was no apparent secure way to transfer MLH tokens to users after login
 * 
 * Fix any issues that would be raised during the development process 



## What We Accomplished
The first item that was tackled was understanding the existing code base.  Obviously

## What Needs To Happen


## Final Note
If you think the problems discussed above are rare occurrences or symptoms of some disease of inexperience or lesser skill, think again.  These kinds of situations with "we can only do what we can do" strategies happen all the time.  You could even ask my [dad](https://www.linkedin.com/in/emmanuel-ablaza/).

Here's to never seeing *this* again:


![ungodlycodebase](https://user-images.githubusercontent.com/14167519/43817344-eaab4404-9aa6-11e8-9e0b-34053cf02511.PNG)
