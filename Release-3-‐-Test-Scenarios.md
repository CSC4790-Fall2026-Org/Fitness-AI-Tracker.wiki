# Release 3 – Test Scenarios

**Project:** Fitness AI  
**Team:** Patrick McCormack and Kovas Jeleniauskas  
**Testing Date:** November 15, 2026

## Test Results

The following tests were performed to evaluate the main features of Fitness AI, including barcode scanning, nutritional information, AI recommendations, calorie tracking, saved foods, and health profiles.

| Test Scenario | Expected Result | 11/15/2026 |
|---|---|---|
| Scan a valid food barcode | Correct food product is identified and displayed | Pass |
| Scan an invalid barcode | App displays an appropriate error message | Fail |
| Scan the same barcode twice | Duplicate scans are prevented | Pass |
| Retrieve nutritional information | Calories, protein, carbohydrates, and fat display correctly | Pass |
| Scan a product with missing nutritional information | App handles missing information without crashing | Not Tested |
| Generate AI food analysis | AI successfully analyzes the scanned product | Pass |
| Generate personalized recommendations | Recommendations reflect the user's health profile and fitness goals | Pass |
| Save a scanned food | Product is added to Saved Foods | Pass |
| View saved food history | Previously saved products display correctly | Pass |
| Search saved foods | Search returns matching saved products | Pass |
| Delete a saved food | Selected product is removed from Saved Foods | Pass |
| Track daily calorie intake | Calories from logged foods are added to daily total | Pass |
| Check daily calorie goal | Remaining calories update correctly after logging food | Pass |
| Save health profile information | Changes to the user's health profile are saved | Pass |
| Restart application | Saved foods and health profile information persist after reopening | Pass |
| Navigate between app screens | All main screens load without errors | Pass |

## Testing Summary

- **Total Test Scenarios:** 16
- **Passed:** 14
- **Failed:** 1
- **Not Tested:** 1
- **Pass Rate:** 93.3% of executed tests

## Known Issues

### Invalid Barcode Handling

- **Issue:** The application does not display the expected error message when an invalid barcode is scanned.
- **Expected Behavior:** The app should notify the user when a barcode is invalid or cannot be identified.
- **Status:** Needs to be fixed before the final release.

## Remaining Testing

- Test how the app handles products with missing nutritional information.
- Fix and retest invalid barcode error handling.
- Continue testing application functionality before the final release.