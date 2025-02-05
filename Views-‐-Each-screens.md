# Login/Register Screen

| Story ID | Description | Dependencies | Story Points | Risk Level | Milestone |
|----------|-------------|--------------|--------------|------------|-----------|
| US 03.01.01 | Create a profile with a unique username | None | 2 | Low | Half-way |

# Home Screen (Mood History)

| Story ID | Description | Dependencies | Story Points | Risk Level | Milestone |
|----------|-------------|--------------|--------------|------------|-----------|
| US 04.01.01 | View mood history in reverse chronological order | US 01.01.01 | 3 | Medium | Half-way |
| US 04.02.01 | Filter mood history by recent week | US 04.01.01 | 2 | Low | Final |
| US 04.03.01 | Filter mood history by emotional state | US 04.01.01 | 2 | Low | Final |
| US 04.04.01 | Filter mood history by reason text | US 04.01.01 | 2 | Low | Final |

# Add Mood Screen

| Story ID | Description | Dependencies | Story Points | Risk Level | Milestone |
|----------|-------------|--------------|--------------|------------|-----------|
| US 01.01.01 | Add a mood event with date, time, emotional state, trigger, and social situation | None | 3 | Medium | Half-way |
| US 01.02.01 | Implement emotional states | US 01.01.01 | 2 | Low | Final |
| US 01.03.01 | Implement consistent emoticons and colors | US 01.02.01 | 2 | Low | Final |
| US 02.01.01 | Express reason why using brief text (max 20 chars or 3 words) | US 01.01.01 | 1 | Low | Final |
| US 02.02.01 | Express reason why using a photograph | US 01.01.01 | 2 | Medium | Final |
| US 02.03.01 | Ensure photographic image storage is under 65536 bytes | US 02.02.01 | 2 | Medium | Final |
| US 02.04.01 | Specify social situation | US 01.01.01 | 1 | Low | Final |

# Mood Details Screen

| Story ID | Description | Dependencies | Story Points | Risk Level | Milestone |
|----------|-------------|--------------|--------------|------------|-----------|
| US 01.04.01 | View details of a mood event | US 01.01.01 | 2 | Low | Half-way |
| US 01.05.01 | Edit a mood event | US 01.04.01 | 2 | Medium | Final |
| US 01.06.01 | Delete a mood event | US 01.04.01 | 1 | Low | Final |

# Mood Sharing Screens

| Story ID | Description | Dependencies | Story Points | Risk Level | Milestone |
|----------|-------------|--------------|--------------|------------|-----------|
| US 05.01.01 | Request to follow another user's recent mood | US 03.01.01 | 3 | High | Half-way |
| US 05.02.01 | Grant permission for others to follow your recent mood | US 05.01.01 | 2 | Medium | Final |
| US 05.03.01 | View recent moods of followed users in reverse chronological order | US 05.02.01 | 3 | Medium | Final |
| US 05.04.01 | Filter followed moods by recent week | US 05.03.01 | 2 | Low | Final |
| US 05.05.01 | Filter followed moods by emotional state | US 05.03.01 | 2 | Low | Final |
| US 05.06.01 | Filter followed moods by reason text | US 05.03.01 | 2 | Low | Final |

# Maps Screens

| Story ID | Description | Dependencies | Story Points | Risk Level | Milestone |
|----------|-------------|--------------|--------------|------------|-----------|
| US 06.01.01 | Attach current location to a mood event | US 01.01.01 | 3 | High | Half-way |
| US 06.02.01 | View a map of filtered mood history events with locations | US 06.01.01 | 3 | Medium | Final |
| US 06.03.01 | View a map of filtered followed moods with locations and usernames | US 06.01.01, US 05.03.01 | 3 | High | Final |
| US 06.04.01 | View a map of the most recent moods within 5 km | US 06.01.01 | 4 | High | Final |

# Offline Mode (System Feature)

| Story ID | Description | Dependencies | Story Points | Risk Level | Milestone |
|----------|-------------|--------------|--------------|------------|-----------|
| US 07.01.01 | Add, edit, or delete a mood event offline and sync when online | US 01.01.01 | 4 | High | Final |



Milestone Notes:
- Half-way checkpoint: Core screens and essential features
- Final checkpoint: Enhancement features and complex integrations