# Deploying to Render

Follow these steps to deploy your backend server to Render:

## 1. Prepare your Repository
Make sure your `backend` folder is pushed to a GitHub repository. If you are pushing the entire `finalapp` project, you will need to tell Render to use the `backend` folder as the **Root Directory**.

## 2. Create a Web Service on Render
1. Go to [Render Dashboard](https://dashboard.render.com/).
2. Click **New** > **Web Service**.
3. Connect your GitHub repository.
4. **Configuration**:
   - **Name**: `job-portal-backend` (or your choice)
   - **Root Directory**: `backend` (Important if your repo is the whole project)
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: Free Plan (available)

## 3. Set Environment Variables
In the **Environment** tab of your Render service, add the following variables:
- `MONGODB_URI`: Your MongoDB Atlas connection string (e.g., `mongodb+srv://...`)
- `JWT_SECRET`: A long secure random string.
- `PORT`: `5000`

## 4. Update the Mobile App
Once deployed, Render will provide a URL like `https://job-portal-backend.onrender.com`.
Go to `lib/services/api_service.dart` in your Flutter project and update `baseUrl`:
```dart
static const String baseUrl = 'https://job-portal-backend.onrender.com/api';
```
