# Final Release Retrospective

## What Went Well

The final release was mostly focused on cleanup, and we were able to complete most of what we wanted. We fixed several bugs that came out of Release 3 testing and alpha testing:

- The invalid barcode error message now works correctly (#25).
- The calorie goal no longer changes when the user's profile stays the same (#26).
- The AI now gives more relevant suggestions (#20).

Most of these improvements came from reworking our backend prompts so the AI would respond more consistently.

By the final release, the app worked through the full user flow:

- Scan a food barcode
- Retrieve nutrition information
- Generate a personalized AI food score
- Suggest better alternatives
- Track daily calories
- Save foods
- Chat with the AI coach

We also started the poster and lightning talk earlier than we had in previous releases. This gave us more time to rehearse, and we were able to present without notecards.

We also updated the wiki with the final report, user stories, issues, AI usage, and an updated architecture diagram.

## What Could Be Improved

A few issues are still open:

- The AI score can still vary slightly for the same food (#24).
- The database issue related to separating users is still open (#22).

AI inconsistency was a challenge throughout the semester, especially because we used free models. A paid model or a more structured scoring system would probably make the results more consistent.

We also did not get to implement manual food search for products that are not available in Open Food Facts, and we did not test how the app handles products with missing nutrition data.

From a project-management perspective, we should have pushed code to GitHub more often. A lot of our later work was not committed until near the end of the project. We also could have started the final report earlier instead of completing much of it during the last week.

---

## 10.1 Reflection

### What Went Well

- We got the shallow trench working early: **scan → nutrition data → AI result**.
- Everything after that built on top of the original end-to-end flow.
- We ended up with more features than we originally planned, including:
  - AI Coach
  - Daily calorie goals
  - Better food alternatives
- Switching to free AI models allowed us to keep the project free.
- We kept GitHub, the wiki, and our sprint logs updated fairly consistently.
- We worked well as a team and were able to divide the work without many problems.

### What Could Be Improved for a Future Project

- Commit and push code more often instead of making large commits.
- Test outside of class and on different devices earlier.
- Plan for AI inconsistency from the beginning instead of addressing it near the end.
- Write test cases earlier and test more edge cases, including missing nutrition data.
- Start presentations and the final report earlier.

### Lessons Learned

- Get a basic version working end to end first, then add features.
- AI is very useful, but its output still needs to be checked.
- Free tools come with tradeoffs, including rate limits and less consistent output.
- Real users find problems that developers often miss.
- Our alpha testers found a bug that we had not noticed ourselves.
- Keeping documentation updated throughout the semester is much easier than doing it all at the end.

---

## 10.2 Curriculum

### Most Useful Courses and Topics

**CSC 4700 – Software Engineering** was the most useful course for this project. User stories, sprints, Kanban boards, testing, and using GitHub as a team all carried directly into our senior project.

**Organization of Programming Languages** also helped because neither of us had much experience with TypeScript or React Native before this project. The course helped us become more comfortable learning unfamiliar languages and programming environments.

Our data structures and general programming courses were also useful when working with JSON data from the food API and AI responses.

### Topics We Would Like to See Added

- Mobile app development
- React Native and Expo
- Working with APIs
- Building a simple backend server
- Using LLM APIs
- Prompt engineering
- More hands-on Git practice
- Branches, merge conflicts, and pull requests before starting senior projects

---

## 10.3 Advice

- Pick a project you actually care about. It makes the long semester much easier.
- Get the simplest version of your idea working first and build from there.
- Push to GitHub often and do not let all of the code sit on one person's laptop.
- Test on real devices and outside of class before every release.
- Start presentations and slides earlier than you think you need to.
- Use AI to help, but read and understand what it gives you before using it.
- Keep your logs and wiki updated every week so you are not scrambling at the end.
- Communicate with your partner often and divide the work early.
- Have
