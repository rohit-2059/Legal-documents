# 🚀 Setting Up Google Places API for Location Functionality

## Step 1: Get Google Places API Key

1. **Go to Google Cloud Console**: https://console.cloud.google.com/
2. **Create a new project** or select an existing one
3. **Enable the Places API**:
   - Go to "APIs & Services" → "Library"
   - Search for "Places API"
   - Click on "Places API" and enable it
4. **Create API credentials**:
   - Go to "APIs & Services" → "Credentials"
   - Click "Create Credentials" → "API Key"
   - Copy the generated API key

## Step 2: Update .env File

Replace `YOUR_GOOGLE_PLACES_API_KEY_HERE` in your `.env` file with your actual API key:

```
GOOGLE_API_KEY=your_actual_api_key_here
```

## Step 3: Test the Location Feature

1. **Start your Flask app**:

   ```bash
   python app.py
   ```

2. **Open your browser** and go to: http://127.0.0.1:5000

3. **Search for any task** (e.g., "PAN Card Application")

4. **On the task details page**, scroll down to the "Offline Application" section

5. **Click "Find Nearest Center"** button - it will:
   - Ask for location permission
   - Find nearby centers using Google Places API
   - Show the nearest center with address
   - Provide a "Get Directions" button

## 🔧 How It Works

- **Frontend**: Uses browser's Geolocation API to get user's current location
- **Backend**: Sends location data to Google Places API via `/find_centers` route
- **Result**: Returns nearest center name and address
- **Directions**: Opens Google Maps with directions from user's location to the center

## 🛠️ Troubleshooting

### If location doesn't work:

1. **Check browser permissions** - allow location access
2. **Verify API key** is correctly set in `.env` file
3. **Check console** for any JavaScript errors
4. **Ensure HTTPS** (for production) - geolocation requires secure context

### If no centers are found:

1. **Try increasing search radius** (default is 5km)
2. **Check if the location has centers** for that specific service
3. **Verify API key** has Places API enabled and proper billing setup

## 💡 Features Added

✅ **Real-time location detection**
✅ **Nearby center search**
✅ **Google Maps integration**
✅ **Error handling for location issues**
✅ **Loading indicators**
✅ **Responsive design**

## 🎯 Example Usage

When someone searches for "PAN Card Application":

1. They see the offline steps
2. They click "Find Nearest Center"
3. Browser asks for location permission
4. App searches for "PAN Card Facilitation Center" nearby
5. Shows nearest center with address
6. Provides direct link to Google Maps for directions

Enjoy your enhanced Legal Task Portal! 🎉
