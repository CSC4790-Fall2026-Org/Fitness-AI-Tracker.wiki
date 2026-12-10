**1. Final Artifacts Links**

1.1 Final Abstract with Project Title and Team Member Name: https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/abstract/FitnessAI_Abstract

1.2 Final Poster: 
![](https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/poster/Final%20Fitness%20Ai%20Poster.jpg)

1.3 Lightning Talk: https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/lightning-talk/FitnessAi%20Lightning%20Talk.pptx

1.4 Project Management: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker

1.5 Final Demo Video: https://villanova-my.sharepoint.com/personal/koberm01_villanova_edu/_layouts/15/stream.aspx?id=%2Fpersonal%2Fkoberm01%5Fvillanova%5Fedu%2FDocuments%2F2026%20Senior%20Projects%2FFitness%20AI%2FFinalDemo%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E34b4e19f%2D4844%2D49b6%2Db1ab%2D497298b9dd5e

**2. Requirements**
2.1 Key User Stories: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/User-Stories

2.2 Requirements Analysis Artifact: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Sketches

**3. Scope Adjustments**
The fundamental concept of our project remained mostly unchanged throughout the semester: scanning the barcode of a food product, fetching its nutritional information, and using AI to analyze how this particular food corresponds to the user's needs/goals . The scope around this concept evolved while developing the project. Release 1 demonstrated the shallow trench by using the phone camera to scan the barcode and fetch nutrition information of the selected food item via Open Food Facts API. Release 2 included health profile and personalized AI analysis with the corresponding explanation. Release 3 went even further and implemented features that were not initially envisioned because of using the AI, such as generating daily calorie intake from the user profile, adding an AI Insights coach that the user can communicate with, suggesting healthier alternatives and implementing the expanded Saved Foods page including history, search, and deletion functions. Our technical pivot was the AI provider. We planned to use an OpenAI model in our tech stack, however, we decided to use the two free LLM providers, Groq and Gemini, which made the project still free, although we had more problems with obtaining consistent output. Some planned features were toned down. We delayed manual food search as a contingency to scanning failure, and we swapped out product comparisons in our initial abstract for the simpler "Better Alternatives."

**4. Risks**
https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Risk-identification-and-mitigation-plans

**5. Design**

5.1 Design Narrative: Fitness AI is a React Native app developed using Expo with five tabs: Home, Scan Food, Saved, AI Insights, and Health Profile, all managed using Expo Router. Once the user scans a barcode, the application uses the phone's camera through expo-camera to read the barcode and request nutritional information from the Open Food Facts API. This nutrition information is sent along with the user's health profile to our AI server written in Node.js and Express. The server processes four types of requests: food analysis, daily calorie and macro goals, daily insights, and AI coach chat. These requests are then forwarded through FreeLLMAPI to free LLM providers such as Groq and Gemini, which return scores, explanations, healthier alternatives, and other AI-generated responses back to the app.

Health profile information, saved foods, and daily nutrition data are stored locally on the device using AsyncStorage. There were three major changes from our initial design. First, we decided to use free LLM providers instead of an OpenAI model. Second, we introduced a separate backend server to store API keys and forward all AI requests. Finally, the scan history that used Supabase in Release 2 was switched to local storage using AsyncStorage, allowing saved foods, health profile information, and daily nutrition data to be stored separately on each user's device without requiring an account.

5.2 Design Diagrams: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Design-Diagram-Marketecture

**6. Implementation**
6.1 Development Environment: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Tech-Stack

6.2 Implementation Challenges: Our biggest obstacles came from connecting the different parts of the app. Early on, getting the project running on our phones through Expo Go was difficult, and one of our phone cameras wouldn't work with the scanner. We also had GitHub push errors and compatibility problems after updating Expo, which we fixed by updating our dependencies together and merging through pull requests. Getting the app, our Express server, and the AI to communicate took several debugging sessions, and the app sometimes worked in class but failed elsewhere. We fixed this by sending all AI requests through one server endpoint and testing outside of class before each release. We switched from OpenAI to FreeLLMAPI (Groq and Gemini) to avoid the financial aspect, but the output was less consistent. Our alpha testers saw the daily calorie goal change even when the profile hadn't, so we refined our prompts to make the results more reliable. Supabase scan history only partly worked, so we moved saved foods to on-device storage. Finally, Open Food Facts doesn't have every product, so we added "not found" error messages for barcodes the database can't match.

6.3 Code Samples:
1. Open Food Facts lookup and "not found" handling
When a barcode gets scanned we look it up in Open Food Facts. If the product isn't there we show an error instead of the app crashing (this was issue #23).

const response = await fetch(
  `https://world.openfoodfacts.org/api/v2/product/${scannedBarcode}.json`
);

const data = await response.json();

if (data.status !== 1 || !data.product) {
  setError('Food not found in Open Food Facts.');
  return;
}

setProduct(data.product);
void runAnalysis(data.product);

2. Personalized AI analysis using the saved health profile
Before the AI analyzes a food, we load the user's saved health profile from the phone. If there's no profile we don't run the analysis, since the whole point is that it's personalized.

const savedProfile = await AsyncStorage.getItem(PROFILE_KEY);

if (!savedProfile) {
  setNoProfile(true);
  setAnalysis(null);
  return;
}

const profile = JSON.parse(savedProfile);

const result = await analyzeFood(productData, profile);

setAnalysis(result);

So the flow is basically: saved health profile + scanned food → analyzeFood() → personalized AI result

3. Express server → FreeLLMAPI
FreeLLMAPI works the same way as OpenAI's API, so we could still use the normal OpenAI JavaScript library. We just point it at FreeLLMAPI running on our machine instead of OpenAI, and it sends the request to one of the free providers.

const client = new OpenAI({
  apiKey: process.env.FREELLMAPI_API_KEY,
  baseURL: "http://127.0.0.1:31415/v1",
});

This is where the AI actually gets called. "auto" just lets FreeLLMAPI pick whichever free model is available:

const response = await client.chat.completions.create({
  model: "auto",
  messages: aiMessages,
});

4. One AI endpoint for the app
Every AI feature in the app goes through the same endpoint on our server:

const response = await fetch(`${API_URL}/api/ai`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(body),
});

Each request has a type so the server knows which prompt to use:

{ type: 'food-analysis', prompt }
{ type: 'nutrition-goals', profile: simplifiedProfile }
{ type: 'daily-insight', profile: simplifiedProfile, nutritionContext }

Instead of the app connecting to a bunch of different services, everything goes: Expo app → /api/ai → Express server → FreeLLMAPI → Groq / Gemini

5. Saved Foods moved to on-device storage
Saved foods are stored on the phone with AsyncStorage now, so it doesn't need an account or a database. Each saved food gets a random id and the time it was saved.

const SAVED_FOODS_KEY = 'fitness_ai_saved_foods';

export async function getSavedFoods(): Promise<SavedFood[]> {
  const stored = await AsyncStorage.getItem(SAVED_FOODS_KEY);

  if (!stored) return [];

  const foods: SavedFood[] = JSON.parse(stored);

  return Array.isArray(foods) ? foods : [];
}

export async function saveFood(
  food: Omit<SavedFood, 'id' | 'savedAt'>
): Promise<SavedFood> {
  const foods = await getSavedFoods();

  const newFood: SavedFood = {
    ...food,
    id: `${Date.now()}-${Math.random().toString(36).slice(2, 10)}`,
    savedAt: new Date().toISOString(),
  };

  const updatedFoods = [newFood, ...foods];

  await AsyncStorage.setItem(
    SAVED_FOODS_KEY,
    JSON.stringify(updatedFoods)
  );

  return newFood;
}

6. Old Supabase implementation vs. new implementation
Old version (Release 2). Scan history was saved to a Supabase table, but this only partly worked:

const { error: saveError } = await supabase
  .from('scan_history')
  .insert({
    barcode,
    product_name: product.product_name,
    brand: product.brands,
    calories: product.nutriments?.['energy-kcal_serving'],
    protein: product.nutriments?.proteins_serving,
    carbs: product.nutriments?.carbohydrates_serving,
    fat: product.nutriments?.fat_serving,
  });

New version (final). It saves to the phone instead, and it also keeps the AI score and verdict so they show up in Saved Foods:

await saveFood({
  barcode,
  productName,
  brand,
  servingSize,
  calories,
  protein,
  carbs,
  fat,
  imageUrl,
  aiScore,
  aiVerdict,
});

6.4 User Interface: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Images-of-Project-UI

**7. Testing**
7.1 Test Scenarios: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Test-Cases

7.2 Alpha Test Results: https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Release-3-–-Alpha-Testing-Report

7.3 Known Issues: 
| Issue | Description | Status |
|---|---|---|
| #24 | AI score and response vary for the same scanned food item | Open |
| #22 | Database does not distinguish between users and their scanned items | Open |
| #26 | Calorie goal changes without profile updates | Closed |
| #25 | Invalid barcode does not display error message | Closed |
| #23 | App shows blank screen or crashes when scanned barcode is not found | Closed |
| #21 | Scanned item shows calories but all macronutrients display 0 | Closed |
| #20 | AI returns irrelevant suggestion for scanned food item | Closed |

**8. AI Usage**
https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/AI-Usage

**9. Future Plans for the Project**
For now, it seems like we are most likely just going to continue having the project as it is. It may be something that we continue working on here and there just as a hobby, but with other priorities, we do not intend on pursuing it as an independent study or developing the project further. We also will probably not be developing this into something that can go on the market. Our app uses AI models that are completely free and a server which we are hosting ourselves, so it needs significantly more improvement before it could even be used by real users. The things that we might work on next time, if ever, would be manual food search for items that are not in the database and improvements to other aspects--like our database, food scoring, and cybersecurity. It would be okay with either of us or any future Senior Projects students taking it and continuing with it--all information is available on our GitHub.

**10. Project Retrospective**
https://github.com/CSC4790-Fall2026-Org/Fitness-AI-Tracker/wiki/Final-Release-Retrospective

