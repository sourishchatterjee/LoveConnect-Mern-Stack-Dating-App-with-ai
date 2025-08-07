💖 LoveConnect (Dating App) — Technical & Functional Documentation

                        ✅ Project Overview
This is a feature-rich dating application inspired by apps like Tinder and Bumble.
It allows users to find potential matches based on location and preferences, swipe to like or dislike, and chat once a mutual match is created.
-------------------------------------------------------------------
⚙️ Technical Stack
💻 Layer	🛠 Technology	✨ Description

1.Frontend---->	React.js--->	Modern, reactive UI with swipe animations/Shad CN Ui, chat UI.

2.Backend--->	Node.js + Express--->	REST API for authentication, profile, match & chat.

3.Database--->	MongoDB--> Stores user profiles, matches, chats, swipes.

4.Real-time	Socket.io-->	Enables instant messaging between matches.

5.File Storage---->	Multer---->	Stores user profile images,securely.

6.Authentication---->	JWT	Access & refresh tokens for secure sessions.


-------------------------------------------------------------------
                   🔒 Authentication & User Management
📝 Signup & Login
✅ Users can sign up using email/password.
✅ Passwords are hashed using bcryptjs and crypto-js for security.
✅ Email verification can be implemented to confirm real users.
-------------------------------------------------------------------
                      🔑 JWT Authentication
✅ On login, we issue access token (short-lived) & refresh token (long-lived).
✅ Tokens are stored securely in cookies.

🔃 Forgot Password / Reset
✅ Users can request a reset link via email.
✅ Backend validates tokens (using joi for input validation) and allows secure password reset.
-------------------------------------------------------------------
                  👤 User Profile & Preferences
✅ Users can create & edit their profiles: name, bio, photos, gender, age, interests.
✅ Upload multiple photos (handled by Multer).
✅ Set preferences: gender preference, age range, distance radius.
✅ Location is saved from UI via browser geolocation API (we also used Google API to detect real address).
-------------------------------------------------------------------
                      📍 Geo-Location & Matching
💡 Location Storage
✅ When users sign in and create a profile, their latitude & longitude are fetched from the frontend and saved in the database.
✅ We also use Google API to get the real-world address if needed.

⚙️ Finding Nearby Users
✅ Instead of implementing Haversine formula manually, we use MongoDB’s $geoNear aggregation stage.

🔎 Why $geoNear?
✅ $geoNear automatically uses Haversine formula internally, making distance calculation highly efficient.
✅ Finds documents close to a specified point and sorts them by distance.
✅ Much faster and more scalable than manual looping.
-------------------------------------------------------------------
                    👈👉 Swiping & Matching System
✅ Users can swipe right (like) or left (dislike).
✅ When two users both like each other, a match record is created in MongoDB.
✅ Users can view their matches on the matches page and start real-time chats via Socket.io or get in-app notifications.
-------------------------------------------------------------------
                       💬 Chat & Messaging
✅ Once matched, users can enter a private chat room.
✅ Real-time messaging is handled via Socket.io:

💬 Text messages.

📷 Send images in messages.

🤖 AI-generated jokes to help keep the chat engaging.

✅ Read receipts (seen status).

✅ Messages are stored in MongoDB with metadata: sender, timestamps, read status.
-------------------------------------------------------------------
                        ⚡ Admin Dashboard
✅ Admins can:

View all users.

Suspend or delete abusive accounts.

Handle reported profiles.

View metrics: active users, matches, messages.
-------------------------------------------------------------------
                   💵 Monetization Features
✅ Premium plans, e.g.:

Unlimited swipes.

See who liked you first.

✅ Stripe integration to handle payments securely.
-------------------------------------------------------------------
                          💬 Summary
✨ LoveConnect is a modern, full-featured dating app with real-time swiping and chat, location-based matching, strong security practices, and future-ready monetization.
It uses advanced backend techniques like $geoNear for efficient distance filtering and Socket.io for instant messaging.
With a robust admin panel and premium features, it is designed to be scalable, secure, and engaging for users.

