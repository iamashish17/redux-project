## Overview

A clean demo showing how Redux actually works in a real frontend app  
(user interaction → action → state update → UI re-render).

### What's inside

- Proper Redux store setup + Provider wrapping
- Modern slice-based reducers (using Redux Toolkit)
- Clean action → dispatch pattern from components
- Well-organized selectors for reading state
- Realistic async flow (API calls with loading / success / error handling)

### Quick start

```bash
git clone <your-repo-url>
cd redux-project
npm install
npm run dev

API keys (required)
This demo pulls photos/videos from Unsplash, Pexels, and Giphy — so you'll need to create a .env file in the root folder and add your keys:
VITE_UNSPLASH_KEY=your_unsplash_access_key
VITE_PEXELS_KEY=your_pexels_api_key
VITE_GIF_KEY=your_giphy_or_tenor_api_key