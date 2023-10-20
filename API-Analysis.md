## Introduction
The API will be depending on many objects that will be used together to construct the whole system:
1. Users (authentication, subscription included).
2. Tags.
3. Chat groups (messages, user information included).
4. Articles.
5. Courses.
6. Gamification data.
7. Search module.
8. Study planner
(They will be open for addition or removal of those objects for the sake of optimization: the must ones for now are API related ones)

Now let's take them one by one.
___
## Users
The system as a whole will depend on the existence of users so this will be the main object in our Platform.
Our target for our platform is mainly students.

**Routes:**
- Get all users (output: array of users)  ----> elastic search: optional.
- Get users who have common name (input: name) (output: array of users).
- Get a specific user by username, email (output user object).
- Get feed (output: list of objects \[articles, chat groups, courses]).
- Create new user (input: all except id, groups, articles) (output: name, username, email, age, phone).
- Update user data (input: anything except ID, username) (output: OK status or rejected).
- Delete a user (output: OK or rejected).

**Resources:**
- ID: string
- Full name: string.
- Username: string.
- Email: string.
- Age: number.
- Phone number: string.
- Password: string.
- Image: object.
- User level: number.
- User points: number.
- User badges: array of strings.
- List of interests: array of interest objects.
- List of joined groups: array of strings (group ID).
- List of published articles: array of strings (article ID).
#### Authentication
authentication will be something applied to users when making login, logout.
It will have 2 routes.

**Routes**
1. login (input: username, password) (output: JWT or rejected).
2. Social login (input: ) (output: token object)
3. logout (Output: OK Or rejected).
4. Reset password (input: ) (output: string having a link).
5. Verify email (input: ) (output: string having a link).

#### Subscription
The system will have some subscription system which will require user to add payment method and either saving it for later payments or making it only one time payment.
We will be using Visa cards.

**Routes:**
1. Get Payments (output: array of payment objects)
2. Add payment (input: payment data) (output: Payment object)
3. Delete Payment (input: payment data) (output: OK or rejected)
4. Make a payment (input: payment data) (output: OK or rejected)

**Resources:**
- Cards: array of payment objects.
- Payment history: Array of payment history objects.

**Notes:**
- User will have a place to see his saved payment cards, which will make him see card names and number only.
___
## Tags
Tags are the things that defines each user, chat group, articles and courses categories or interests (classification tags)
They are used to making people find things that match their interests easily and put everyone in his right place.

There will be neither routes nor resources for tags because each entity will have its own routes for manipulating tags like addition, removal of them.
Their names will be different: 
- For users, they will be named interests.
- For chat groups, articles and courses they will be categories.
___
## Chat Groups
Chat groups will be made in order to make people with same interests talk to each other easily and make people who are interested in something find some peers to talk to.

**Operations:**
- Get all groups (output array of group objects).
- Get groups which are related to some category (input: category name) (output: array of group objects).
- Get groups that have common name (search) (input: some name) (output: array of group objects).
- Get a specific group by name (input: some name) (output: group object).
- Create new group (input: title, description, categories, image) (output: group object).
- Delete a group (input: ID) (output: OK or rejected).
- Update group data (input: title, description, categories, image) (output: Group object).

**Resources:**
- ID: string.
- Title: string.
- Description: What is the group is made for.
- Image: object.
- Categories: array of strings.
- Owner: string (user ID).
- List of admins: array of strings (user ID).
- List of users: array of strings (user ID).
- Group Level: string.
- Group Badges: array of strings.

#### Messages
inside each group there will be messages which will be having some endpoints.

**Routes**
1. Get messages: get all messages (output: array of message objects).
2. Get messages by content: give the user the messages that contain some content related to some keywords (input: keywords) (output: array of message object).
3. Create message (input: content) (output: Ok or rejected).
4. Edit message (input: content) (output: Ok or rejected).
5. Remove message (input: ID) (output: Ok or rejected).

**Resources:**
* Content: string.
* Edited flag: boolean.
* Date: auto generated.

#### Users Information for Each Group
We will also get, add and remove users with each chat group.

**Routes**
1. Get users: get all users (output: array of user ID)
2. Get users by keyword: get some users with names include some keyword (input: keyword) (output: array of ID)
3. Add user: (input: user ID) (output: Ok or rejected)
4. Remove user: (input: ID) (output: Ok or rejected)
___
## Articles
Our system will be having articles for users to suggest them to users based on their interests or for surfing and reading them like medium.

**Routes:**
- Get all articles (output: array of articles).
- Get articles who are related to the same category (output: array of articles).
- Get some articles by title (output array of articles).
- Create new article (input: title, content) (output: title, content).
- Update an article (input: title, content) (output: OK status or rejected).
- Delete an article (input: ID) (output: OK or rejected).

**Resources:**
- ID: string.
- Title: string.
- Content: object.
- Comments: array of objects (entity).
- Likes: array of user IDs (entity).
- List of categories: array of strings.
___
## Courses
same as articles but with courses, they will be links and description for them only to make user go to official website to take the chosen course.

**Routes:**
- Get all courses (output: array of course objects).
- Get courses who are related to some category (output: array of course objects).
- Get some courses by title (output array of course objects).
- Create new course (input: title, content, link) (output: title, content, link).
- Delete a course (input: ID) (output: OK or rejected).

**Resources:**
- ID: string.
- Title: string.
- Content: string.
- Link: string.
- Thumbnail: image.
- Stars: number.
- Number of people who have attended: integer.
- Reviews: array of comment objects.
- List of categories: array of strings.
___
## Gamification Data
For each user, there will be some data added to him to make the process of learning or being inside the system funnier.
Each user will be given points, level and badges and make ranking for the whole system for students that have more points or levels.
Those will be provided in each student profile as certificates or something like that (decision on how they will be visualized will be taken soon).

**Routes**
1. Add badge: this will add badge to some user (input: badge name) (output: OK or rejected).
2. Delete a badge: delete a badge if its purpose was inactive (input: badge name) (output: OK or rejected).
4. Increase level (output: OK or rejected).
5. Add points (input: number of points) (output: OK or rejected).
6. Remove points (input: number of points) (output: OK or rejected).

**Resources** will be defined in each entry by itself, not on their own:
1. User level: number.
2. User points: number.
3. User badges: array of strings.
4. Group Badges: array of strings.
5. Group Level: number.

**Notes:**
- Levels will be increased only, we will never decrease the level of someone.
- Points are open for addition and removal.
- Badges may be deleted or not depending on our decision for it:-
	- If it's open for removal, we should mention that user has taken this badge before for something, but he has not done this something for a while, so we removed the badge.
	- If not, then we should but the date of the badge.

___

## Study Planner
The study planner will be used to make some help for each student to give something like timetable for the whole week.

**Routes**
1. Get study plan: returns the whole study plan for the week (output: array of arrays).
2. Add slot: adds a slot in the timetable with some name for it (input: slot time and a name for it) (output: OK or rejected).
3. Delete Slot: removes a slot from the timetable (input: slot time).
4. Edit slot: Edit slot time or name (input: slot time, name) (output: OK or rejected).

**Resources**
- ID: string.
- Slot time: Time.
- Name: string.

**Notes:**
- When user adds a slot, it may be accepted or rejected:
	- accepted: when the slot is empty and the user adds some new slot on this time.
	- Rejected: if the user is trying to add some slot in a non-empty slot.
___

## Some Basic Objects.

#### User
1. Returned user object when any other user searches for him will have: full name, username, age, level, points, badges, interests, groups and articles.
2. The same will be returned when the user creates an account, but with phone number included.
3. Payment Object will be the card name and number

#### Chat Group 
1. Chat group objects that will be returned when searching will include: group title, group image, categories and number of members.
2. When user want to see a specific group he will see: group title, description, image, categories and number of members.
3. The returned object when user searches for message or surf them will be: message content, date and user full name.
4. The returned object when a new group is created or updated will have: title, description, list of interests.
5. When people search for users inside any chat group they will see: user full name, image.
#### Articles
1. Articles search will return: title, some of the article content, user full name, number of likes and number of comments.
2. When user goes into a specific article: he will see the same but with the whole content of the article, categories and detailed comments.
3. When a new article is created or updated, this will return: title, description, list of interests.

#### Courses
1. Courses search will return: title, description, number of people who took it, number of reviews and stars.
2. When User goes into a specific course: he will see the same with addition to: course link, reviews content


#### Study plan
1. When the user requests to see the study plan, then the requested object will be array of arrays of objects.
	- Each element of the array will contain a day of the week
	- Each object inside the inside array will contain a slot time.