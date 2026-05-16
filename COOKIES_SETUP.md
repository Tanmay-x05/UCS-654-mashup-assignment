# YouTube Cookie Setup Instructions

## The Problem
YouTube now requires authentication to prevent bot downloads. You need to provide your browser cookies.

## Solution: Export Cookies (5 minutes)

### Step 1: Install Browser Extension
1. Open Chrome (or Firefox/Edge)
2. Go to: https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc
3. Click "Add to Chrome"

### Step 2: Export YouTube Cookies
1. Go to https://www.youtube.com in your browser
2. **Make sure you're logged in to YouTube**
3. Click the extension icon (puzzle piece) in Chrome
4. Click "Get cookies.txt LOCALLY"
5. Click "Export" button
6. Save the file as `cookies.txt`

### Step 3: Place Cookies File
1. Move the downloaded `cookies.txt` file to your project folder:
   ```
   C:\Users\vishe\Desktop\mashup\UCS654_Mashup_assignment_1\
   ```
2. The file should be in the SAME folder as `102316085.py`

### Step 4: Run Your Program
```bash
python 102316085.py "diljit dosanjh" 11 44 "songs.mp3"
```

## Verification
When you run the program, you should see:
```
Using cookies from cookies.txt
```

If you see this warning instead:
```
WARNING: No cookies.txt found
```
Then the cookies file is not in the right location.

## Alternative: Firefox Extension
If you use Firefox:
1. Install: https://addons.mozilla.org/en-US/firefox/addon/cookies-txt/
2. Follow same steps as above

## Troubleshooting

### "cookies.txt not found"
- Make sure the file is named exactly `cookies.txt` (not `cookies.txt.txt`)
- Make sure it's in the same folder as your Python script

### Still getting 403 errors
- Make sure you're logged into YouTube when exporting cookies
- Try exporting cookies again
- Make sure the cookies.txt file is not empty

## Why This Works
The cookies make yt-dlp appear as your logged-in browser session, bypassing bot detection.
