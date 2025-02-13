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
| - Use current user's username to access their mood filter/s | - UserProfile |
| - Update user's filter in order to solely display mood events that occurred within the past week | - MoodFilter |
| - Update user's filter in order to solely display mood events that contain a specific emotional state | - MoodFilter |
| - Update user's filter in order to solely display mood events that contain the keyword inside of the trigger | - MoodFilter |
| - Retrieve mood events of followed users in reverse-chronological order | - FirebaseDB |
| - Save any changes to the user’s filter to the database | - FirebaseDB |
| - Display recent mood events from followed users, based on the user’s edited filter properties and the retrieved data | - MoodFilter |

## SearchUsersView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

## AddMoodView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - Collaborator 1 |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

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




