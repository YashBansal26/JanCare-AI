# Deploying JanCare AI (Render + MongoDB Atlas, free tiers)

`render.yaml` creates two services:
- **jancare**: the Node API, which also serves the built React app (one URL for the whole site)
- **jancare-ml**: the Python ML service

## 1. Database: MongoDB Atlas
1. Create a free M0 cluster at https://cloud.mongodb.com
2. Database Access: add a user and password.
3. Network Access: allow `0.0.0.0/0` (Render free plans have no fixed IP).
4. Connect → Drivers: copy the URI and add the database name, e.g.
   `mongodb+srv://USER:PASS@cluster0.xxxx.mongodb.net/jancare?retryWrites=true&w=majority`

## 2. Push the code to GitHub
    git add -A && git commit -m "Add Render deployment" && git push

## 3. Create the services on Render
1. https://dashboard.render.com → New → Blueprint → pick this repo.
2. When asked, set:
   - `MONGO_URI`: the Atlas URI from step 1
   - `ML_SERVICE_URL`: `https://jancare-ml.onrender.com` (if Render gave the ML
     service a different URL, update this later under jancare → Environment)
3. Deploy. `JWT_SECRET` is generated automatically.

## 4. First-time data
In Render → jancare → Shell:

    cd backend && npm run create-admin && npm run seed-doctors

## Notes
- Free Render services sleep after about 15 minutes idle, so the first request can take 30–60 s.
- Lab-report OCR and the deep-learning model are optional add-ons and are left out to stay within free-tier memory.
