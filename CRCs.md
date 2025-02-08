CRCs are WIP as deliberation should be held for what CRCs could be merged or separated, added or deleted.
---
- * indicates points of contention, higher thinking could effect what CRCs stay or not


# MoodEvent

| Responsibilities | Collaborators |
|------------------|--------------|
| - Store essential event details (emotional state, date and time, textual explanation))| - Mood History |
| - Include optional event details (trigger, social situation, photo) | - UserProfile |
| - Includes methods for adding, deleting and editing a mood event| - MoodHistory |

# MoodHistory

| Responsibilities | Collaborators |
|------------------|--------------|
| - Shows previous mood events in a list  | - MoodEvent |
| - Shown in reverse chronological order | - UserProfile |
| - Ability to filter by date, emotional state or keyword | - MoodFilter |

# MoodFilter

| Responsibilities | Collaborators |
|------------------|--------------|
| - Filter mood events by date, emotional state or keyword | - MoodEvent |
| - Filter following list by the same criteria | - MoodHistory |
| - Supports map-based filtering for user and following | - MapView |

# UserProfile

| Responsibilities | Collaborators |
|------------------|--------------|
| - Store unique username | - MoodEvent |
| - Maintain list of followers | - MoodFollowing |
| - Manage following permissions | - MoodSharing |
- *MoodFollowing and MoodSharing could be implemented into UserProfile

# MoodFollowing

| Responsibilities | Collaborators |
|------------------|--------------|
| - Track most recent mood events of followed users | - MoodEvent |
| - Manage list of followed users | - UserProfile |
| - Support filtering of followed users mood events | - MoodFilter |

# MoodSharing

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow users to request permission to follow others | - UserProfile |
| - Grant or deny follow requests | - MoodFollowing |

# MapView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Display mood events on the map | - MoodEvent |
| - Accepts and displays filtered mood events for both user and following mood events| - MoodFilter |

# OfflineSync

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow adding, editing and deleting mood events while offline | - MoodEvent |
| - sync changes when connection reestablished | - Firebase DB |

# Firebase DB 

| Responsibilities | Collaborators |
|------------------|--------------|
| - Store and retrieve all user and mood event data | - MoodEvent |
| - Handle permissions for mood sharing | - MoodSharing |
| - sync offline changes | - OfflineSync |

- *Firebase could be trivial and integrated into other classes instead

