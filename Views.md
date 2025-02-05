### **Screen List, User Stories, and Dependencies**  

#### **1️⃣ Main Screens**  
| Screen Name | User Story | Dependencies |  
|------------|------------|-------------|  
| **Login/Register Screen** | US 03.01.01 - Create a profile with a unique username | - |  
| **Home Screen (Mood History List)** | US 04.01.01 - View mood history in reverse chronological order | - |  

#### **2️⃣ Mood Management Screens**  
| Screen Name | User Story | Dependencies |  
|------------|------------|-------------|  
| **Add Mood Screen** | US 01.01.01 - Add a mood event | - |  
|- | US 01.02.01 - Predefined emotional states | - |  
|- | US 02.01.01 - Add a text reason | - |  
|- | US 02.02.01 - Add a photo as a reason | - |  
|- | US 02.04.01 - Specify social situation | - |  
| **View Mood Details Screen** | US 01.04.01 - View details of a mood event | US 01.01.01 |  
| **Edit Mood Screen** | US 01.05.01 - Edit a mood event | US 01.01.01 |  
| **Delete Mood Option** | US 01.06.01 - Delete a mood event | US 01.01.01 |  

#### **3️⃣ Mood Filtering Screens**  
| Screen Name | User Story | Dependencies |  
|------------|------------|-------------|  
| **Filter Mood History Screen** | US 04.02.01 - Filter history by recent week | US 04.01.01 |  
|- | US 04.03.01 - Filter history by emotional state | US 04.01.01 |  
|- | US 04.04.01 - Filter history by reason text | US 04.01.01 |  

#### **4️⃣ Mood Sharing Screens**  
| Screen Name | User Story | Dependencies |  
|------------|------------|-------------|  
| **Follow Request Screen** | US 05.01.01 - Request to follow another user | US 03.01.01 |  
| **Grant Follow Permission Screen** | US 05.02.01 - Grant permission to follow | US 05.01.01 |  
| **Following Mood Events List** | US 05.03.01 - View recent moods of followed users | US 05.02.01 |  
| **Filter Following Mood List** | US 05.04.01 - Filter by recent week | US 05.03.01 |  
|- | US 05.05.01 - Filter by emotional state | US 05.03.01 |  
|- | US 05.06.01 - Filter by reason text | US 05.03.01 |  

#### **5️⃣ Maps & Geolocation Screens**  
| Screen Name | User Story | Dependencies |  
|------------|------------|-------------|  
| **Attach Location to Mood Screen** | US 06.01.01 - Add location to a mood event | US 01.01.01 |  
| **Mood History Map Screen** | US 06.02.01 - Show history moods on map | US 06.01.01, US 04.01.01 |  
| **Following Mood Map Screen** | US 06.03.01 - Show followed moods on map | US 06.01.01, US 05.03.01 |  
| **Nearby Moods Map Screen** | US 06.04.01 - Show moods within 5km | US 06.01.01, US 03.01.01 |  

#### **6️⃣ Offline Handling Screens**  
| Screen Name | User Story | Dependencies |  
|------------|------------|-------------|  
| **Offline Mode Handling** | US 07.01.01 - Allow adding/editing while offline | US 01.01.01, US 01.05.01, US 01.06.01 |  
| **Sync Changes Screen** | US 07.01.01 - Sync changes when online | US 07.01.01 |  

#### **7️⃣ "Wow" Factor Screens (TBD)**  
- None yet