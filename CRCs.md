CRCs are WIP as deliberation should be held for what CRCs could be merged or separated, added or deleted.
---

# MoodEvent

| Responsibilities | Collaborators |
|------------------|--------------|
| - Store essential event details (emotional state, date and time, textual explanation))| - Mood History |
| - Include optional event details (trigger, social situation, photo) | - UserProfile |
| - Includes methods for adding, deleting and editing a mood event| - MoodHistory |
| | -MapView |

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

# MoodFollowing

| Responsibilities | Collaborators |
|------------------|--------------|
| - Track most recent mood events of followed users | - MoodEvent |
| - Manage list of followed users | - UserProfile |
| - Support filtering of followed users mood events | - MoodFilter |

# MoodSharing

| Responsibilities | Collaborators |
|------------------|--------------|
| - Allow users to  | - MoodEvent |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# MapView

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - MoodEvent |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# OfflineSync

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - MoodEvent |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# Firebase DB 

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - MoodEvent |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

