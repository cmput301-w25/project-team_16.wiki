# Model Classes

## MoodEvent

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## UserProfile

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## MoodFilter

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# Firebase Database

## FirebaseDB

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# UI Views

## FeedView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Use the current user's username to access their mood filter/s | - UserProfile |
| - Update user's filter in order to solely display mood events that occurred within the past week | - MoodFilter |
| - Update user's filter in order to solely display mood events that contain a specific emotional state | - MoodFilter |
| - Update user's filter in order to solely display mood events that contain the keyword inside of the trigger | - MoodFilter |
| - Retrieve mood events of followed users in reverse-chronological order | - FirebaseDB |
| - Display recent mood events from followed users, based on the user’s edited filter properties and the retrieved data | - MoodArrayAdapter |
| - Apply any mood filter changes to the database | - FirebaseDB |

## SearchUsersView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Retrieve other users from the database to display and recommend to the current user | - FirebaseDB |
| - Retrieve users with usernames that contain the search keyword/characters | - FirebaseDB |
| - Display these users| - UserProfile |
| - Update the user’s list of pending follow requests when the follow button is clicked, as well as the pending requests list of the user who was requested to be followed | - UserProfile |
| - Update a user’s list of followers when the unfollow button is clicked, as well as the unfollowed user's following list | - UserProfile |
| - Save any changes to any user to the database | - FirebaseDB |
| - Create a new view for a user's profile if the current user clicks on them | - ProfileView |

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
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## ProfileView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## AddPhotoDialog

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## LoginView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## SignUpView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## ResetPasswordView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# UI Components

## MoodArrayAdapter

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## ImageUploader

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## LocationService

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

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




