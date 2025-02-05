# User Story Hierarchy

*Screens*
|- *Login/Register Screen*
|      |-**US 03.01.01 - Create a profile with a unique username**

|- *Home Screen (Mood History)*
|      |-**US 04.01.01 - View mood history in reverse chronological order**
|      |      |-***US 04.02.01 - Filter mood history by recent week***
|      |      |-***US 04.03.01 - Filter mood history by emotional state***
|      |      |-***US 04.04.01 - Filter mood history by reason text***

|- *Add Mood Screen*
|      |-**US 01.01.01 - Add a mood event with date, time, emotional state, trigger, and social situation**
|      |      |-***US 01.02.01 - Implement emotional states***
|      |      |      |-***US 01.03.01 - Implement consistent emoticons and colors***
|      |      |-***US 02.01.01 - Express reason why using brief text (max 20 chars or 3 words)***
|      |      |-***US 02.02.01 - Express reason why using a photograph***
|      |      |      |-***US 02.03.01 - Ensure photographic image storage is under 65536 bytes***
|      |      |-***US 02.04.01 - Specify social situation***

|- *Home Details Screen*
|      |-**US 01.04.01 - View details of a mood event**
|      |      |-***US 01.05.01 - Edit a mood event***
|      |      |-***US 01.06.01 - Delete a mood event***

|- *Mood Sharing Screen*
|      |-**US 05.01.01 - Request to follow another user's recent mood**
|      |      |-***US 05.02.01 - Grant permission for others to follow your recent mood***
|      |      |      |-***US 05.03.01 - View recent moods of followed users in reverse chronological order***
|      |      |      |      |-***US 05.04.01 - Filter followed moods by recent week***
|      |      |      |      |-***US 05.05.01 - Filter followed moods by emotional state***
|      |      |      |      |-***US 05.06.01 - Filter followed moods by reason text***

|- *Maps Screen*
|      |-**US 06.01.01 - Attach current location to a mood event**
|      |      |-***US 06.02.01 - View a map of filtered mood history events with locations***
|      |      |-***US 06.03.01 - View a map of filtered followed moods with locations and usernames***
|      |      |-***US 06.04.01 - View a map of the most recent moods within 5 km***

*System Features*
|- *Offline Mode*
|      |-**US 07.01.01 - Add, edit, or delete a mood event offline and sync when online**