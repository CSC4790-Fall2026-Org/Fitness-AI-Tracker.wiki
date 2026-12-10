We used AI in two ways this semester. Inside the app it does the food scoring, daily goals and the AI insights. Outside the app we used it while building everything -- mostly for code help, debugging (especially in the beginning when we were trying to get everything connected for both of us) and making images for our wireframe, process view and slideshows.

## 8.1 Project Functionality

How AI is used in the app:
- AI is pretty much the main part of our app. You scan a food and the AI looks at the nutrition info and your health profile. Then it gives a score out of 100, allergen warnings if there are any, an explanation and some healthier options
- It also makes your daily calorie, protein, carb and fat goals based off your profile (age, weight, height, goal, diet, conditions)
- The home screen has a short daily tip based on what you ate so far that day
- The AI Insights tab is a chatbot "coach." You can ask it fitness or nutrition questions and it uses your profile to answer

How it works technically:
- The app doesn't talk to the AI directly. It sends a request to our Express server (/api/ai) and the server sends it to the AI through FreeLLMAPI -- this way the API keys aren't on the phone
- Requests get sent from callAIServer in src/lib/api.ts (lines 24-49). The server URL is in the .env file (line 1)
- server/index.js lines 18-21 set up the OpenAI SDK client pointed at our FreeLLMAPI endpoint. Lines 268-271 is where the AI actually gets called
- server/index.js lines 138-291 checks what type of request it is (chat, nutrition-goals, daily-insight or food-analysis) and builds the right prompt
- Food analysis prompt: src/lib/api.ts lines 195-236, called from scanner.tsx line 75. Returns JSON (score, verdict, allergenWarning, explanation, suggestions)
- Nutrition goals prompt: server/index.js lines 54-97, called from profile.tsx line 472. Returns JSON (calories, protein, carbs, fat, explanation)
- Daily insight prompt: server/index.js lines 99-130, called from index.tsx line 182. Returns 1-3 sentences of plain text
- Chatbot prompt: server/index.js lines 23-52, called from insights.tsx line 174. Returns normal chat text
- Before anything goes to the AI we clean up the Open Food Facts data and the profile into simpler JSON (api.ts lines 59-193). That way the AI is going off the actual label and not just guessing
- Sometimes the model puts it's JSON inside code blocks so we strip those out before parsing (api.ts lines 250-260 and 383-393)
- The prompts tell the AI not to make stuff up about the user and not to diagnose anything. It also has to say it isn't medical advice

(*AI used here to help locate the exact lines within our code*)

Models used:
- Only free models -- Groq and Google Gemini. We didn't pay anything for the AI
- No OpenRouter. We used FreeLLMAPI instead which is pretty similar but we host it ourselves. The server asks for model "auto" and FreeLLMAPI just picks whatever free provider is available
- We were originally going to use an OpenAI model but switched so the project could stay free

## 8.2 Software Engineering

How we used AI to build the project:
- Checking syntax and cleaning up code so it was easier to read or ran better
- Debugging. This was alot in the beginning when we were connecting Expo Go to the backend and trying to get it working on both of our computers. It also helped with some GitHub errors and stuff that broke after updating Expo
- Fixing our prompts so the AI gave back proper JSON and was more consistent. Mostly after alpha testing when the calorie goal kept changing everytime you regenerated it
- Images for the wireframe and process view, and the architecture diagram
- Writing and proofreading our retrospectives, user stories, logs, poster and slides

Models and IDE:
- Claude (free plan & free trial) -- debugging, writing and the diagrams
- Gemini (free) -- wireframe and process view images
- VS Code with the Expo extension

How it helped:
- Debugging was way faster. Some of the setup errors would of taken us forever on our own
- We got to add more then we planned, like the AI coach and daily goals
- Neither of us made a full mobile app before so it helped us learn React Native, Expo and Express quicker
- Our documentation and presentations were clearer

How it slowed us down:
- Sometimes the AI was just wrong or gave outdated answers. Expo changed a couple times during the semester so we had to double check with the actual docs
- A few fixes worked at first and then broke something else
- The AI in our app was hard to keep consistent. Same food, different score. The calorie goal kept changing too so it took a few rounds of changing the prompts to fix it

Deskilling:
- A little. We used AI for syntax and smaller fixes so sometimes we didn't really get why a fix worked. Writing code fully on our own felt slower than before. We tried to read through the code and understand it before we used it though

New skills:
- Prompt engineering and getting an AI to give back reliable JSON
- Connecting a mobile app to a backend and an AI API
- Using REST APIs like Open Food Facts and working with React Native, Expo and Express
- Not just trusting what the AI says and actually checking it