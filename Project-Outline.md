Petera Major
Project Title: SmartPantryMuse – RecipeApp

• Project Description:
SmartPantryMuse is an interactive mobile and web application designed to help users find recipes based on ingredients they already have at home. The app uses AI to suggest meal ideas, provides detailed recipes, and allows users to bookmark their favorites. It aims to reduce food waste, encourage healthy eating, and simplify meal planning.

• Problem Addressed
SmartPantryMuse addresses the following problems such as:
- Food waste from unused or forgotten ingredients
- Difficulty finding meal ideas that fit dietary goals
- Lack of beginner-friendly recipe instructions

• Platform
- Mobile: Android (Expo Go), iOS (Expo Go), Android (Expo Go)
- Web: Progressive Web App (PWA) via browsers

• Front-End & Back-End Support
Front-End:
  Built with React Native, Expo, and TypeScript. The UI includes a splash screen, choice screen for dietary goals, recipe results, and a chat interface with AI.

Back-End:
  Node.js + Express server for handling API calls. The backend proxies’ requests to:
  OpenAI API  for  recipe suggestions & instructions
   Spoonacular API  for  ingredient-based recipe search

• App Functionality:
- User selects dietary goal & enters allergies
- App fetches recipes matching user input
- App includes an interactive AI chat to suggest meals based on user ingredient input & gives recipe instructions, calories & serving size
- User can bookmark favorite recipes but will be redirected to sign up/ log in
- App saves dietary preferences in Firebase Firestore
- App user authentication (sign up, login, logout) is handled with firebase
- App has responsive UI for web and mobile

• Design
- App has a splash screen with logo and “Get Started” button
- Dietary goal selection page
- Home screen with search bar for food entered recipes
- Recipe card display with images, titles, and heart icon on home page
- Chat screen with AI bubbles & user input
- Profile page showing saved dietary goals and bookmarks


• Changelog
M1: Initial app wireframes, splash screen, basic navigation
M2: Connected Spoonacular API, built recipe results screen
M3: Integrated OpenAI chat for meal suggestions
M4: Added Firebase user login/signup, Firestore save goal
M5: Backend server (Node.js + Express) to handle API keys securely
Final: Polished UI, added keyboard fix, backend deployed, GitHub repo prepared
