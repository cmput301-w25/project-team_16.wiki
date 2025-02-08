CRCs are WIP as deliberation should be held for what CRCs could be merged or separated, added or deleted.
---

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
| - Responsibility 1 | - MoodEvent |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# MoodFollowing

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - MoodEvent |
| - Responsibility 2 | - Collaborator 2 |
| - Responsibility 3 | - Collaborator 3 |

# MoodSharing

| Responsibilities | Collaborators |
|------------------|--------------|
| - Responsibility 1 | - MoodEvent |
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

