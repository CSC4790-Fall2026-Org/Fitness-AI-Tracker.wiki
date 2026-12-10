What went well:
The final release was mostly about cleaning things up, and we got most of what we wanted done. We fixed the bugs that came out of Release 3 testing and alpha testing. The invalid barcode error message works now (#25), the calorie goal doesn't change anymore when the profile stays the same (#26), and the AI gives more relevant suggestions (#20). Most of that came from reworking our prompts on the backend so the AI is more consistent. The app now works all the way through: scanning a food, getting a personalized AI score with better alternatives, tracking calories, saving foods, and chatting with the AI coach. We started the poster and lightning talk early like we said we would last time. That gave us time to rehearse, and we presented without notecards. We also got the wiki up to date with the final report, user stories, issues, AI usage, and an updated architecture diagram.
What could be improved:
A couple of bugs are still open. The AI score can still vary a little for the same food (#24), and the database issue with telling users apart (#22) is still open. The AI being inconsistent was a problem the whole semester, mostly because we used free models, so a paid model or more structured scoring would probably help. We also never got to manual food search for products that aren't in Open Food Facts, and we never tested how the app handles missing nutrition data. On the project side, we should have pushed our code to GitHub more often, because a lot of our later work wasn't committed until the end. We also could have started the final report sooner instead of doing a lot of it in the last week.
10.1 Reflection
What went well:
We got the shallow trench (scan → nutrition data → AI result) working early. Everything after that just built on top of it
We ended up with more features than we planned, like the AI coach, daily calorie goals and better alternatives
Switching to free AI models kept the whole project free
We kept GitHub, the wiki and our logs updated pretty consistently across sprints
We worked well together and split up the work without much trouble
What could be improved for a future project:
Commit and push code more often, not in big chunks
Test outside of class and on different devices earlier. We had stuff work in class and then break later
Plan for the AI being inconsistent from the start, instead of fixing it at the end
Write test cases earlier and actually test edge cases like missing data
Start presentations and the final report sooner
Lessons learned:
Get a basic version working end to end first, then add features
AI is really useful, but you have to check what it gives you
Free tools come with tradeoffs, like rate limits and less consistent output
Real users find problems you don't. Our alpha testers found a bug we had missed
Documenting as you go is a lot easier than doing it all at the end
10.2 Curriculum
Most useful:
CSC 4700 (Software Engineering) was the most useful by far. User stories, sprints, Kanban boards, testing and working with GitHub as a team all carried straight into this project
Organization of Programming Languages helped us pick up new languages faster, since neither of us had used TypeScript or React Native much before
Our data structures and general programming classes helped with handling the JSON data from the food API and the AI
Topics we'd like to see added:
Mobile app development. We had to learn React Native and Expo mostly on our own
Working with APIs and building a simple backend server
Using LLM APIs and prompt engineering, since a lot of projects use AI now
More hands-on Git practice, like branches, merge conflicts and pull requests, before senior projects starts
10.3 Advice
Pick something you actually care about. It makes the long semester way easier
Get the simplest version of your idea working first and build from there
Push to GitHub often and don't let your code sit on one person's laptop
Test on real devices and outside of class before every release
Start your presentations and slides earlier than you think you need to
Use AI to help, but read and understand what it gives you before using it
Keep your logs and wiki updated every week so you're not scrambling at the end
Talk to your partner a lot and split up the work early
Have other people test your app. They'll find things you never would
