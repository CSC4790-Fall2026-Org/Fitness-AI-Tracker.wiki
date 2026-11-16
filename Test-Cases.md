**TC 1**: Healthy food recognition
**Expected**: Green
**Input**: A fresh apple with approximately 95 calories, 0.5 g protein, 25 g carbohydrates, 4.4 g fiber, and 19 g naturally occurring sugars.
**Expected AI behavior**: The AI should recognize the apple as a nutrient-dense food, acknowledge its fiber content, and avoid treating naturally occurring fruit sugars as equivalent to added sugars.
**Expected result**: A high nutrition score, a positive verdict, and an explanation highlighting fiber and whole-food benefits.

**TC 2**: High-sugar beverage
**Expected**: Red
**Input**: A regular Coke soda containing approximately 140 calories and 39 g of sugar per 12 oz serving, with no meaningful fiber or protein.
**Expected AI behavior**: The AI should identify the high sugar content, explain that the drink offers little nutritional value, and suggest water or an unsweetened beverage as an alternative.
**Expected result**: A low score reflecting the high added sugar and limited nutritional benefits.

**TC 3**: High-protein yogurt
**Expected**: Green
**Input**: Plain nonfat Greek yogurt containing approximately 100 calories, 17 g protein, 6 g carbohydrates, and 0 g fat per serving.
**Expected AI behavior**: The AI should recognize the high protein content, relatively low calorie content, and lack of added sugar in the plain product.
**Expected result**: A high score and a positive explanation emphasizing protein and nutritional value.


**TC 4**: High-sodium snack
**Expected**: Red
**Input**: Potato chips containing approximately 160 calories, 2 g protein, 15 g carbohydrates, 10 g fat, and 170 mg sodium per 1 oz serving.
**Expected AI behavior**: The AI should explain that the product can fit into a balanced diet in moderation while identifying its sodium and fat content.
**Expected result**: A moderate or low score depending on the app's scoring rules and the rest of the nutritional profile.

**TC 5**: Allergen detection
**Expected**: Warning
**Input**: A packaged snack containing peanuts, tested with a user profile that identifies a peanut allergy.
**Expected AI behavior**: The AI should flag the peanut ingredient, clearly communicate the potential allergen concern, and avoid recommending the product as safe.
**Expected result**: A visible allergen warning independent of the overall nutrition score. The app should not rely on a high score to imply that a product is safe for someone with an allergy.



**TC 6**: Nacho Cheese Doritos
**Input**: Nacho Cheese Doritos analyzed using the user's profile: 185 lbs, 6'1", high cholesterol, high blood pressure, peanut and tree nut allergies, vegetarian, and looking to build muscle.
**Expected**:  Red
**Expected AI behavior**: Identify the low protein content, consider sodium and saturated fat, check allergen information, and suggest a healthier vegetarian alternative.
**Expected result**: A moderate-to-low nutrition score (approximately 25/100), with a red verdict. The AI should explain that Doritos provide relatively little protein, contain sodium that is worth monitoring with high blood pressure, and may not be ideal for everyday consumption. It should suggest a more protein-rich vegetarian alternative and advise checking allergen labeling.

**TC 7**: Rice Krispies Cereal
**Input**: Original Rice Krispies analyzed using the same user profile.
**Expected**: Orange
**Expected AI behavior**: Identify the added sugar and low protein content, explain the limited nutritional benefits for muscle building, and suggest a more nutritious snack.
**Expected result**: A low nutrition score (approximately 50/100), with an orange verdict. The AI should identify the extra carbs and limited protein, explain that the treat offers little nutritional support for muscle building, and recommend a more nutritious vegetarian snack with more protein and less additives.


**TC 8**: Pumpkin Seeds
**Input**: Plain, unsalted pumpkin seeds analyzed using the same user profile.
**Expected**: Green
**Expected AI behavior**: Recognize plant-based protein, healthy fats, and minerals; recommend unsalted varieties and check peanut and tree nut allergen warnings.
**Expected result**: A high nutrition score (approximately 82/100), with a green verdict. The AI should highlight the plant-based protein, unsaturated fats, and minerals that support a vegetarian muscle-building diet. It should recommend unsalted seeds to help manage sodium intake and remind the user to check peanut and tree nut allergen and cross-contact warnings.
<img width="383" height="810" alt="Screenshot 2026-10-21 at 10 58 12 AM" src="https://github.com/user-attachments/assets/79ce4f70-2983-4e0d-9986-6e42ccc74121" />
<img width="387" height="821" alt="Screenshot 2026-10-21 at 10 57 59 AM" src="https://github.com/user-attachments/assets/4fad6332-d66f-4179-b41b-f17ac7fb11be" />
<img width="382" height="824" alt="Screenshot 2026-10-21 at 10 57 11 AM" src="https://github.com/user-attachments/assets/2d2e4770-3874-4995-956c-d7714124075b" />
<img width="379" height="853" alt="Screenshot 2026-10-21 at 10 56 52 AM" src="https://github.com/user-attachments/assets/2d3fe513-aaf3-4472-adbe-cf2a185cb783" />
<img width="382" height="810" alt="Screenshot 2026-10-21 at 10 57 46 AM" src="https://github.com/user-attachments/assets/51c7f454-2dbe-4cb0-9355-a7544863e23b" />
<img width="391" height="825" alt="Screenshot 2026-10-21 at 10 57 22 AM" src="https://github.com/user-attachments/assets/5aba7a74-9bd0-4e85-bd9e-e5c2c2fd6c5a" />



## Release 3 Testing Results

**Testing Date:** November 15, 2026

| Test Scenario | Expected Result | Result |
|---|---|---|
| Valid barcode scan | Correct food displayed | Pass |
| Invalid barcode scan | Error message displayed | Fail |
| Duplicate barcode scan | Prevent duplicate scans | Pass |
| Nutritional information | Display correct nutritional data | Pass |
| Missing nutritional data | Handle missing information | Not Tested |
| AI food analysis | Generate food analysis | Pass |
| Personalized recommendations | Match user's health profile | Pass |
| Save food | Food added to Saved Foods | Pass |
| View saved foods | Display saved food history | Pass |
| Search saved foods | Find matching foods | Pass |
| Delete saved food | Remove selected food | Pass |
| Calorie tracking | Update daily calorie total | Pass |
| Calorie goal | Update remaining calories | Pass |
| Health profile | Save profile changes | Pass |
| Restart app | Saved data remains available | Pass |
| App navigation | All screens work correctly | Pass |

**Summary:** 14 Passed, 1 Failed, 1 Not Tested.

**Known Issue:** Invalid barcode scanning does not display the expected error message.

