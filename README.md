# Ayush Ayurveda Assistant
 
A web app that brings together Ayurveda-related health information and simple wellness tools.
 
**Live demo:** https://ayush-ayurveda.netlify.app/
 
<!-- Add your existing screenshots here -->
 
## What is this project?
A health information website with an Ayurveda theme that combines disease information, listings and simple tools.
 
## The Problem
People usually have to search many different websites to find health information, nearby hospitals or doctors.
 
## The Solution
| Problem | How this project helps |
|---|---|
| Information is scattered | Disease details in one section |
| Hard to find a nearby hospital | Search by PIN code |
| Not sure about body weight status | BMI calculator |
| English is a barrier | Page translation |
 
## How a User Uses It
1. Open the site and sign in if asked.
2. Browse a disease in AyuFit.
3. Find hospitals by PIN code or doctors by city.
4. Check BMI or ask the chatbot.
 
**Who it is for:** Anyone who wants basic health and Ayurveda information.
 
## Features
- **AyuFit:** browse diseases and their details
- Doctor and product listings by city
- Medical products page
- Hospital finder by PIN code (OpenStreetMap)
- BMI calculator
- Rule-based chatbot
- Page translation with Google Translate
- Sign in with Clerk
 
> Information here is for learning only and is not medical advice.
 
## Tech Stack
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Framer Motion
- **Backend:** Node.js, Express, MongoDB (user reviews)
- **Services:** Clerk, Nominatim, Overpass API
 
## Run Locally
```bash
git clone https://github.com/golu19102003/Ayush-Ayurveda-Assistant.git
cd Ayush-Ayurveda-Assistant/Frontend
npm install
npm run dev
```
`Frontend/.env`:
```
VITE_CLERK_URL=
VITE_CLERK_PUBLIC=
```
For reviews, in a second terminal:
```bash
cd backend
npm install
npm start
```
`backend/.env`:
```
PORT=3001
MONGODB_URI=
```
 
## Known Limitation
Reviews call a local API, so they work only when the backend runs on your machine.
 
## Author
Pranjal Khandelwal: [LinkedIn](https://www.linkedin.com/in/pranjal-khandelwal-1a46682a4/) · [GitHub](https://github.com/golu19102003)
 
