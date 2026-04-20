# 🚀 Deployment Guide: Intelligence Fusion Dashboard

Follow these steps to push your code to GitHub and deploy it to Render.

## 1. Push to GitHub

1. Go to [GitHub](https://github.com/) and create a new repository:
   - Name: `intelligence-fusion-dashboard`
   - Privacy: Public or Private (your choice)
   - Do **NOT** initialize with a README, license, or .gitignore (we already have them).

2. In your terminal, run these commands (replace `YOUR_USERNAME` with your actual GitHub username):
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/intelligence-fusion-dashboard.git
   git branch -M main
   git push -u origin main
   ```

---

## 2. Set Up MongoDB Atlas

1. Log in to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
2. Create a new Cluster (e.g., "Cluster0", use the M0 free tier).
3. Under **Network Access**, add `0.0.0.0/0` (Allow access from anywhere - Render needs this).
4. Under **Database Access**, create a user (e.g., `db_user`) and set a strong password.
5. In **Clusters > Connect > Drivers**, copy your **Connection String**.
   - It will look like: `mongodb+srv://db_user:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority`
   - Remember to replace `<password>` with your actual password.

---

## 3. Deploy Backend (Render Web Service)

1. Log in to [Render](https://render.com/).
2. Click **New + > Web Service**.
3. Connect your GitHub repository.
4. Settings:
   - **Name**: `intel-fusion-server`
   - **Root Directory**: `server`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node index.js`
5. Click **Advanced** and add the following **Environment Variables**:
   - `MONGODB_URI`: *Your MongoDB connection string*
   - `JWT_SECRET`: *A random 32+ character hex string*
   - `NODE_ENV`: `production`
   - `PORT`: `10000` (Render's default)
6. Once deployed, copy the **Service URL** (e.g., `https://intel-fusion-server.onrender.com`).

---

## 4. Deploy Frontend (Render Static Site)

1. On Render, click **New + > Static Site**.
2. Connect your GitHub repository.
3. Settings:
   - **Name**: `intel-fusion-client`
   - **Root Directory**: `client`
   - **Build Command**: `npm run build`
   - **Publish Directory**: `dist`
4. Click **Advanced** and add the following **Environment Variables**:
   - `VITE_API_URL`: *The Backend Service URL you copied in the previous step* (IMPORTANT: No trailing slash).
5. Click **Create Static Site**.

---

## 5. Final Step: Match CORS

1. Once your **Frontend URL** is live (e.g., `https://intel-fusion-client.onrender.com`), go back to your **Backend Service** on Render.
2. Add one more Environment Variable:
   - `FRONTEND_URL`: *Your Frontend URL*
3. Render will automatically redeploy the backend.

**Congratulations! Your full-stack dashboard is now live!**
