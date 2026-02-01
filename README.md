# Instagram User Analytics Using SQL

## Project Overview
This project focuses on analyzing user interaction and engagement on an Instagram-like platform using SQL.  
The objective is to extract meaningful insights that can support decision-making for **marketing, product, and investor teams**.

Using structured SQL queries on a relational database, the project identifies **loyal users, inactive accounts, engagement patterns, optimal advertising times, popular hashtags, and potential fake accounts**.

---

## Dataset Description
The analysis is performed on an Instagram-style relational database containing the following tables:

- `users`
- `photos`
- `likes`
- `comments`
- `tags`
- `photo_tags`
- `follows`

The dataset represents user activity, content creation, and interaction patterns in a social media platform.

---

## Tools & Technologies
- **MySQL Workbench 8.x**
  - Used for writing and executing SQL queries
  - Provides a reliable interface for relational database management
- **SQL**
  - Used for data exploration, analysis, and insight generation

---

## Approach

### Database Setup
- Created and verified relational tables such as users, photos, likes, comments, tags, photo_tags, and follows
- Ensured proper relationships between tables

### Data Exploration
- Queried individual tables to understand schema, relationships, and data distribution

### Task-Based Analysis
- Wrote SQL queries to address specific business requirements, including:
  - Identifying oldest users
  - Detecting inactive users
  - Finding contest winners
  - Hashtag analysis
  - Best day for ad campaigns
  - User engagement analysis
  - Fake account detection
- Used SQL concepts such as:
  - JOINs
  - GROUP BY
  - ORDER BY
  - HAVING
  - Subqueries

### Insight Compilation
- Interpreted query outputs
- Converted results into business-friendly insights

---

## Key Analyses & Business Insights

### 1. Oldest Users
- Identified the top 5 users based on earliest registration date

**Business Insight:**  
These users represent the most loyal segment and can be targeted for rewards or exclusive promotions to improve retention and daily active users (DAU).

---

### 2. Inactive Users
- Identified users who have never uploaded a photo

**Business Insight:**  
These users can be targeted with re-engagement campaigns to encourage content creation and increase platform activity.

---

### 3. Contest Winner
- Identified the user whose photo received the highest number of likes

**Business Insight:**  
Rewarding top contributors encourages competition, increases content creation, and boosts overall engagement.

---

### 4. Popular Hashtags
- Extracted the top 5 most-used hashtags

**Business Insight:**  
Popular hashtags help brands improve ad targeting, content visibility, and alignment with user trends.

---

### 5. Best Day for Advertisement Campaigns
- Identified the day with the highest number of user registrations

**Business Insight:**  
Launching ad campaigns on high-traffic days maximizes reach, engagement, and marketing ROI.

---

### 6. User Engagement Analysis
- Calculated average posts per user
- Analyzed total photos-to-user ratio

**Business Insight:**  
These metrics provide insight into platform engagement levels and help marketers and investors understand user activity trends.

---

### 7. Bot / Fake Account Detection
- Flagged users who liked every single photo on the platform as potential fake accounts

**Business Insight:**  
Detecting potential bots helps maintain platform authenticity and ensures advertisers and investors rely on genuine engagement metrics.

---

## Results
- Successfully answered all business questions using SQL
- Identified key trends in user behavior and engagement
- Derived insights that can influence:
  - Marketing strategies
  - Product decisions
  - Investor confidence

---

## Skills Demonstrated
- Writing complex SQL queries
- Working with relational databases
- Translating business problems into analytical queries
- Interpreting real-world data to generate actionable insights

---

## Notes
- This project uses an Instagram-like dataset for analytical and educational purposes
- No real user data is involved
