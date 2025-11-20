# Deployment Guide

## Setting up GEMINI_API_KEY for Cloud Deployment

### For Streamlit Cloud:

1. Go to your Streamlit Cloud dashboard: https://share.streamlit.io/
2. Select your app
3. Click on "⚙️ Settings" (or "Manage app")
4. Click on "Secrets" tab
5. Add the following in the secrets editor:

```toml
GEMINI_API_KEY = "AIzaSyCT14qNCwmVM2jWnhFyRNv0Ds3Gk6vpU3s"
```

6. Click "Save"
7. Your app will automatically redeploy with the new secret

### For Heroku:

1. Install Heroku CLI if you haven't already
2. Run this command:
```bash
heroku config:set GEMINI_API_KEY=AIzaSyCT14qNCwmVM2jWnhFyRNv0Ds3Gk6vpU3s
```

Or set it through the Heroku dashboard:
- Go to your app settings
- Click "Reveal Config Vars"
- Add: Key: `GEMINI_API_KEY`, Value: `AIzaSyCT14qNCwmVM2jWnhFyRNv0Ds3Gk6vpU3s`

### For Railway:

1. Go to your Railway project dashboard
2. Select your service
3. Go to "Variables" tab
4. Add new variable:
   - Key: `GEMINI_API_KEY`
   - Value: `AIzaSyCT14qNCwmVM2jWnhFyRNv0Ds3Gk6vpU3s`
5. Click "Add"

### For Render:

1. Go to your Render dashboard
2. Select your service
3. Go to "Environment" tab
4. Add environment variable:
   - Key: `GEMINI_API_KEY`
   - Value: `AIzaSyCT14qNCwmVM2jWnhFyRNv0Ds3Gk6vpU3s`
5. Save changes

### For Other Platforms:

Set the environment variable `GEMINI_API_KEY` with the value `AIzaSyCT14qNCwmVM2jWnhFyRNv0Ds3Gk6vpU3s` in your platform's environment variable settings.

## Local Development

For local development, create a `.env` file in the project root:

```
GEMINI_API_KEY=AIzaSyCT14qNCwmVM2jWnhFyRNv0Ds3Gk6vpU3s
```

The `.env` file is already in `.gitignore` so it won't be committed to GitHub.

