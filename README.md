#  Spotify User Behavior Data Analytics

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/1/19/Spotify_logo_without_text.svg" width="80"/>
</p>

---

##  Dashboard Preview
<p align="center">
  <img src="<img width="678" height="422" alt="image" src="https://github.com/user-attachments/assets/2ee68303-f9bf-488e-ab25-637ea1af0888" />
" alt="Spotify Dashboard" width="100%"/>
</p>

---

## File Details
- **Filename:** `spotify_user_behavior_realistic_50000_rows.csv`
- **Total Records:** ~50,000 user activity records
- **Primary Keys:** `User_ID`, `Session_ID`

---

##  Data Dictionary

| Column Name | Description | Data Type |
|------------|------------|----------|
| **User_ID** | Unique identifier for each user | String |
| **Session_ID** | Unique session identifier | String |
| **Date** | Listening date (YYYY-MM-DD) | Date |
| **Song_Name** | Name of the track | String |
| **Artist** | Artist name | String |
| **Genre** | Music category | Categorical |
| **Listening_Time_Minutes** | Listening time per session | Float |
| **Device_Type** | Device used | Categorical |
| **Subscription_Type** | Free / Premium | Categorical |
| **Skip_Rate** | Song skip percentage | Float |
| **Session_Duration_Minutes** | Total session duration | Float |

---

##  Key Insights & Statistics
-  Most users prefer **Pop, Hip-Hop, and Rock**
-  Average listening time: **~45–60 mins/session**
-  Premium users show **higher engagement**
-  Mobile dominates device usage

---

##  Analysis Suggestions
1. Compare **Free vs Premium engagement**
2. Analyze **genre popularity trends**
3. Study **skip rate behavior**
4. Evaluate **device impact on usage**

---

##  Data Cleaning Notes
- Remove null values from `Song_Name`, `Artist`
- Drop duplicate `Session_ID`
- Convert `Date` → datetime format
- Handle outliers in listening time

---

##  Developed By
### **Sufal Basak**

---

⭐ If you like this project, give it a star!
