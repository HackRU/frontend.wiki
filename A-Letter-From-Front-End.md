

## Shortcomings and Concerns
We are well-aware of several cosmetic and functional issues with the current state of the front-end.  We are sorry that the UX is not the best that it _could have been_; throughout this project our team has expressed a desire to completely redesign the front-end to have UI components that are more clear, clean, and concise.  However, the primary duties I defined when we first signed onto this project for Fall 2018 did not include implementing new features and improving the existing design.  I take full responsibility for this decision, and I elaborate on the process here.

Most of our responsibilities fell under putting out fires, code restructure, integrating the Fall 2018 designs, and then implementing any immediately needed changes to the current design.  We aim to pass on the torch of establishing a better design and style to the Spring 2019 team, in which I personally have high hopes.  

With the support of a more manageable code base, continuous integration with testing, and accessible documentation, the expectations for next semester will be higher.  To this end, I believe we were successful in digging front-end out of its technical debt.

This page serves to elaborate on the "how we got here" aspect of the front-end, and I hope that it can provide some perspective for the next Project Lead and anyone else who wants to work on a front-end for [LCS](https://github.com/HackRU/lcs).  For now, we appreciate your feedback.  Every week we work on [issues](https://github.com/HackRU/frontend/issues), most of them cosmetic.  Feel free to open new issues if you have any constructive feedback. (something other than "this website is 💩" please!) 

## Previously On HackRU...
So why didn't we start from the design perspective?

Let us first rewind to late December/early January 2018.  At the time, the people working on the front-end were in a very difficult spot.  Many of the teams were short on available coders, leaving less manpower for a steady number of ongoing projects.  The RND team was also busied with a separate event, which came with its own issues and deadlines. (The upside was that the event became a valued test battle-ground for many of RND's projects.)  

The relevant result: much of the React ended up being written in a rush by people who hadn't accumulated enough familiarity with React or JavaScript to do so cleanly. However, once it was put together, everything still worked smoothly, so to speak: 
![oldhackru](https://user-images.githubusercontent.com/14167519/43817207-3d08e914-9aa6-11e8-9fca-ac3e7640ca85.PNG)

Let us fast forward to immediately after HackRU Spring 2018 in April.  At this stage, the front-end was functional and pretty responsive.  It was also theme-consistent, which was nice.  But behind this part of the website was a literal code monster, which you can view [here](https://github.com/HackRU/frontend/blob/master/src/not_in_use/UserForm_o.js).  This file, which according to Github, has over 1000 lines, was the result of many injections and code folds.  

### Is this blame?

Absolutely not.  This problem occurs even in single-developer side projects.  When deadlines strike and resources are choked, the decision falls between hacking together a deliverable or not delivering at all.  In an actual company we'd be tackling this at a higher level by negotiating better deadlines and implementing a scheme such as PR<sup>2</sup> or TDD.  In my limited view, to expect such out of an undergraduate-level team of volunteers seems like a mismanagement of expectations.

## Managing Technical Debt
After researching and discussing many of the existing issues with the previous code writers, we classified the problems:
* Unorganized code 
* No evident design documentation (we found a style guide later)
* An inadequate understanding of React
* MLH Logins (a whole separate issue)
* Lack of style discipline

A more succinct way to describe the state of affairs was essentially *technical debt* - in exchange for a quick and functional deliverable for a looming deadline, a large load of brain-work was deferred to those who would take over at a later time.  

Fast forward to the last week of June 2018.  With the August 4/August 5 live-date, I had 5.5 weeks to work with.  The team would be on-boarded in a week, so that left them 4.5 weeks.  We put together a laundry list of things that we absolutely, absolutely, had to do, and another list of things that we absolutely had to do, but later.  _In my decisions, I took a gamble to completely replicate the behavior of the first iteration from Spring 2018 over redesigning from scratch._  This cut out plenty of menial tasks like grunt CSS or HTML/JSX generation from scratch and focused the team's efforts on the JS. 

Absolutely Had To Do:
 * Understand just what was going on and what each component's responsibilities were
 * Refactor the code to have a structure where the components weren't responsible for state manipulation or logic - e.g. incorporate Redux so that the UX and the state could be worked on separately
 * Get rid of using MLH Logins, since there was no apparent secure way to transfer MLH tokens to users after login
 * Fix any issues that would be raised during the development process 

Absolutely Had To Do Later


## What We Accomplished
1.  Understanding the code base - in my opinion this is the brunt of the refactoring process.  Perhaps we could extract a general desire of what needs

## What Needs To Happen


1. Front-end should not be doing MND things.  This needs to stop in order to allow progress.  The team's responsibilities already include implementation, maintenance, testing, and integration.  If important design aspects such as _expected UI flow, color schema, making wireframes, collecting user feedback, tweaking CSS, etc_ are going to be bounced in front-end's direction anyway, then RND may as well absorb the design process away from MND.  The whole premise of having these two teams working independently is *not* to use one team as a staging platform to raise tasks to the other, as this is unfeasible.  We strongly agree that the Dashboard needs redesign, and we believe that process should start while the current team works on this Fall's iteration, so that next semester's team has a design to follow when they are implementing.  We also raise the possibility that front-end may very well recruit designers in order to jump-start this process.

2. Code needs to be refactored (again!), but this time for the purpose of better practice, such as the isolation of responsibilities or avoiding non-deterministic behavior.  This also makes the code much easier to test.  We also want the Flux pattern to be properly implemented - containers should handle connections to the redux store, and components should simply render the necessary JSX.


## Final Note
If you think the problems discussed above are rare occurrences or symptoms of some disease of inexperience or lesser skill, think again.  These kinds of situations with "we can only do what we can do" strategies happen all the time.  You could even ask my [dad](https://www.linkedin.com/in/emmanuel-ablaza/).

Here's to never seeing *this* again:


![ungodlycodebase](https://user-images.githubusercontent.com/14167519/43817344-eaab4404-9aa6-11e8-9e0b-34053cf02511.PNG)
