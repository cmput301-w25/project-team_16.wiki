# Model Classes

## MoodEvent

| Responsibilities | Collaborators |
|------------------|--------------|
| - Store mood event data (emotion, timestamp, location, etc.). | - LocationService |
| - Convert between Firebase and local storage formats. | - ImageUploader |
| - Handle privacy/visibility logic. | - MoodHistory |
| - Manage tags and media attachments. | - PersonalMoodHistory |

## MoodHistory

| Responsibilities | Collaborators |
|------------------|--------------|
| - Fetch and cache mood events from Firebase. | - FirebaseDB |
| - Filter and search mood events. | - MoodEvent |
| - Handle feed queries (following, nearby). | - MoodFilter |
| - Manage event subscriptions. | |

## PersonalMoodHistory

| Responsibilities | Collaborators |
|------------------|--------------|
| - Manage offline access to user's mood events. | - MoodHistory (parent) |
| - Handle local storage of events. | - LocalStorage |
| - Track pending changes. | - MoodEvent |
| - Sync with Firebase when online. | - FirebaseDB |
| - Override read operations for local data. | |

## UserProfile

| Responsibilities | Collaborators |
|------------------|--------------|
| - Manage user data and settings. | - PersonalMoodHistory |
| - Handle follow relationships. | - FirebaseDB |
| - Manage personal mood history. | - AuthService |
| - Handle profile updates. | |
| - Manage blocked users. | |

## MoodFilter

| Responsibilities | Collaborators |
|------------------|--------------|
| - Filter mood events by various criteria. | - MoodEvent |
| - Handle time-based filtering. | - MoodHistory |
| - Filter by emotions. | - PersonalMoodHistory |
| - Filter by keywords. | |
| - Handle location-based filtering. | |

# Firebase Database and Local Storage

## FirebaseDB

| Responsibilities | Collaborators |
|------------------|--------------|
| - Handle all Firebase interactions. | - AuthService |
| - Manage offline persistence. | - MoodEvent |
| - Handle CRUD operations. | - UserProfile |
| - Manage subscriptions. | |
| - Handle batch operations. | |

## LocalStorage

| Responsibilities | Collaborators |
|------------------|--------------|
| - Manage IndexedDB operations. | - PersonalMoodHistory |
| - Store current user's mood events. | - MoodEvent |
| - Store pending changes. | |
| - Handle data persistence. | |
| - Clear local data when needed. | |


# UI Views

## FeedView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Use the current user's username to access their mood filter. | - UserProfile |
| - Update user's filter in order to solely display mood events that occurred within the past week. | - MoodFilter |
| - Update user's filter in order to solely display mood events that contain a specific emotional state. | - MoodFilter |
| - Update user's filter in order to solely display mood events that contain the keyword inside of the trigger. | - MoodFilter |
| - Retrieve mood events of followed users in reverse-chronological order. | - FirebaseDB |
| - Display recent mood events from followed users, based on the user’s edited filter properties and the retrieved data. | - MoodArrayAdapter |
| - Apply any mood filter changes to the database. | - FirebaseDB |

## SearchUsersView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Retrieve other users from the database to display and recommend to the current user. | - FirebaseDB |
| - Retrieve users with usernames that contain the search keyword/characters. | - FirebaseDB |
| - Display these users. | - UserProfile |
| - Update the user’s list of pending follow requests when the follow button is clicked, as well as the pending requests list of the user who was requested to be followed. | - UserProfile |
| - Update a user’s list of followers when the unfollow button is clicked, as well as the unfollowed user's following list. | - UserProfile |
| - Save any changes to any user in the database. | - FirebaseDB |
| - Create a new view for a user's profile if the current user clicks on them. | - ProfileView |

## AddMoodView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Set the new mood event’s emotional state, trigger, and social setting | - MoodEvent |
| - Optionally set the new mood event’s photo | - AddPhotoDialogue |
| - Optionally set the new mood event’s location | - LocationService |
| - Save the new mood event to the user’s mood history when the save button is clicked | - UserProfile |
| - For any user following the current one, update their feeds to show the new mood event by editing/adding the appropriate documents into the database | - FirebaseDB |


## MapView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Retrieve the user's followed mood event info (if not already) | - FirebaseDB |
| - Sort and display mood events on a Google Map with location markers. | - MoodEvent |
| - Alter the amount of mood events displayed on the map, depending on mood event proximity. | - LocationService |
| - Fetch the user’s current location. | - MoodEvent |

Google Maps services API can be added using Gradle: https://github.com/googlemaps/google-maps-services-java 

## ProfileView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Fetch and display a user's profile information. | - FirebaseDB |
| - Show the user’s mood history. | - MoodFilter |
| - Allow follow/unfollow actions. | - MoodArrayAdapter |

## AddPhotoDialog

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow users to choose an image from Gallery, Camera, or remove an existing image. | - AddMoodView |
| - Return the selected image to AddMoodView. | - ImageUploader |

## LoginView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow users to sign in using email and password. | - FirebaseDB |
| - Validate login credentials. | - SignUpView |
| - Redirect to password reset if needed. | - ResetPasswordView |

## SignUpView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow new users to create an account. | - FirebaseDB |
| - Validate input fields (email, password). | - LoginView |

## ResetPasswordView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow users to reset their password. | - FirebaseDB |
| - Send a password reset email. | - LoginView |

# UI Components

## MoodArrayAdapter

| Responsibilities | Collaborators |
|------------------|--------------|
| - Display a list of mood events in a structured format. | - FeedView |
| - Format mood event attributes for the UI. | - ProfileView |
| - Manage UI updates when mood data changes. | - MoodEvent |
| - Save any changes to the to the database | - FirebaseDB |

## ImageUploader

| Responsibilities | Collaborators |
|------------------|--------------|
| - Prompt user to select an image with an acceptable type (png/jpg/etc) and dimensions from device ||
| - Store image and reference to image to database (the images itself will most likely need to be stored separate from mood event info, meaning we may need references) | - FirebaseDB |
| - Store image reference to the mood event | - MoodEvent |
| - Store reference to this image in appropriate documents in database | - FirebaseDB |

## AuthService

| Responsibilities | Collaborators |
|------------------|--------------|
| - Handle authentication. | - FirebaseDB |
| - Manage user sessions. | - UserProfile |
| - Handle password reset. | |
| - Verify email. | |
| - Manage account deletion. | |

## LocationService

| Responsibilities | Collaborators |
|------------------|--------------|
| - Get a user's current location | - UserProfile |
| - Calculate the distance between a user's location and a mood event or multiple mood events. | - MoodEvent |
| - Store location data in appropriate database where and when needed | - FirebaseDB |
| - Geocode locations (such as longitude and latitude, or another method) ||


# Misc

## OfflineSyncService

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## DateUtils (might not need this)

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |




