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
| - Update the user's filter settings when prompted. | - MoodFilter |
| - Retrieve mood events of followed users based on the filter in reverse-chronological order. | - MoodHistory |
| - Display mood events to feed based on the filter. | - MoodArrayAdapter |
| - Permanently apply any mood filter changes to the database. | - PersonalMoodHistory |

## SearchUsersView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Retrieve other users from the database to display and recommend to the current user. | - FirebaseDB |
| - Retrieve and display users with usernames that contain the search keyword/characters. | - FirebaseDB |
| - Update the user’s list of pending follow requests when the follow button is clicked. | - UserProfile |
| - Update the user’s followed list when the unfollow button is clicked. | - UserProfile |
| - Save any changes to users interacted with (followed, unfollowed) through the database. | - FirebaseDB |
| - Go to another user's profile if the current user clicks on them. | - ProfileView |

## AddMoodView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Set the new mood event’s emotional state, trigger, and social setting. | - MoodEvent |
| - Optionally set the new mood event’s photo. | - AddPhotoDialogue |
| - Optionally set the location of the new mood event. | - LocationService |
| - Save the new mood event to the user’s mood history when the save button is clicked. | - PersonalMoodHistory |
| - For any user following the current one, update their feeds to show the new mood event by editing/adding the appropriate documents into the database. | - FirebaseDB |

## MapView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Retrieve the mood events from followed users. | - MoodHistory |
| - Sort and display mood events on a Google Map with location markers. | - MoodEvent |
| - Fetch the user’s current location. | - UserProfile |
| - Alter the amount of mood events displayed on the map, depending on mood event proximity. | - LocationService |
| - Display summarized contents of visible mood events in a list under the map. | - MoodEvent |

Google Maps services API can be added using Gradle: https://github.com/googlemaps/google-maps-services-java 

## ProfileView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Fetch and display the user's own profile information. | - UserProfile |
| - Show the user’s own mood history. | - PersonalMoodHistory |
| - Provide the means to edit their profile (using fragments, etc). | - UserProfile |
| - Fetch and display another user's profile information. | - FirebaseDB |
| - Show another user’s mood history. | - FirebaseDB |
| - Provide the means to follow/unfollow another user. | - FirebaseDB |

## AddPhotoDialog

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow users to choose an image from Gallery, Camera, or remove an existing image. | - AddMoodView |
| - Return the selected image to AddMoodView. | - ImageUploader |

## LoginView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow users to sign in using their email and password. | - FirebaseDB |
| - Retrieve and validate login credentials. | - SignUpView |
| - Redirect to password reset if needed. | - ResetPasswordView |

## SignUpView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow new users to create an account by adding their entered credentials into the database. | - FirebaseDB |
| - Input validation for email, password, and username based on specific guidelines. | - LoginView |

## ResetPasswordView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Send a password reset email with a randomly generated verification number. | - LoginView |
| - Validate the verification number. | - LoginView |
| - Allow users to reset their password after validation (using a fragment, making invisible TextViews visible, etc). | - FirebaseDB |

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
| - Upload an image given by the user when prompted. | - MoodEvent |
| - Generate and return usable thumbnails from images when an event needs to be displayed. | - MoodEvent |
| - Compress images. | |
| - Store compressed images in the appropriate location in the database. | - FirebaseDB |
| - Manage upload progress of images. | - FirebaseDB |
| - Delete images. | - FirebaseDB |

## AuthService

| Responsibilities | Collaborators |
|------------------|--------------|
| - Handles user logins. | - FirebaseDB |
| - Manages user sessions. | - UserProfile |
| - Manages user account deletions. | - FirebaseDB |
| - Handles user password resets. | - FirebaseDB |
| - Handles user email verification process. | - FirebaseDB |

## LocationService

| Responsibilities | Collaborators |
|------------------|--------------|
| - Get a user's current location. | - UserProfile |
| - Calculate the distance between a user's location and a mood event. | - MoodEvent |
| - Store location data in the appropriate place in the database where and when needed. | - FirebaseDB |
| - Geocode locations (such as longitude and latitude, or another method). | |






