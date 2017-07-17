# Project Description
## Project Name: 
****************Where We Eat****************
## Problem Statement
Choosing where to eat is always a complex decision. There are many restaurants people are interested when they are not going to restaurants and struggling which one to choose. However, they can hardly come up with one of these restaurants at the time of picking a restaurant. Maybe they once had a good experience in some restaurants or their friends once shared some with them, but they do not remember the names. Finally, they choose a restaurant to go. When they want to record this experience and share their feelings after dinner with friends, it is hard to find such a platform.
## Proposed Solution
The solution to the above problem is creating a platform where people can create a list of restaurants they are interested, record the feeling about restaurants and share these experiences with people. People can follow others who have similar taste with them and know more restaurants they may like. The official accounts can publish their recommendations and guides of restaurants. Restaurants can have a platform to post their food, get feedbacks from guests and offer discount information.   
## Domain Object
* List of restaurants: created by a general user, #WantToGo #NotBad #Favorite #NeverGoBack etc.
* posts: user's posts about restaurants
* restaurants: searching result 
* menu: restaurants' menu
* associations: includes comments, messages, likes and follows
## Human Users
* General user: registered users 
* Official Accounts: official guide selection accounts 
* Restaurants 
## Goals For Human User
### General User:
1. Login to the website as a general user
2. Logout from the website
3. Search and get a list of users and restaurants
4. See the detail of users and restaurants
5. Mark restaurants and create lists
6. Post experience about a restaurant
7. Follow and comment other users, official accounts, and restaurants 
### Official Accounts:
1. Login to the website as a general user
2. Logout from the website
3. Search and get a list of restaurants
4. See the detail of restaurants 
6. Post recommendations or guide of restaurants
7. Follow and comment restaurants 
### Restaurants:
1. Login to the website as a restaurant owner
2. Logout from the website
3. CRUD the restaurant under his/her account
4. CRUD the menu under the store under his/her account
5. Search and get a list of users and restaurants
6. See the detail of users and restaurants 
7. Respond to comments from users and official accounts
## Human User: Relations with other human users
### General User:
1. Follow, unfollow, send messages to other users and official accounts, and restaurants
2. Mark restaurants
3. Posts about one restaurant
### Official Account:
1. Follow, unfollow, send messages to restaurants
2. Post recommendations of restaurants 
3. Be followed by general users
### Restaurants 
1. Respond to general users and official accounts
2. Be followed by general users and official accounts.
## Human User: Relations with domain objects
### General User:
1. Mark restaurants 
2. Follow and comment on restaurants
### Official User:
1. Recommendations of the guide of restaurants.
2. Follow and comment on restaurants
### Restaurant:
1. CRUD menu
2. Respond to comments 
3. Have some posts about this restaurant
## Domain Object: Relations with other domain objects
### List Of Restaurants:
1. List Of Restaurants contains restaurants
2. List Of Restaurants can be liked
### Restaurants:
1. Restaurants contains menu
2. Restaurants contains comments 
### Menu:
1. Menu is owned by a restaurant
2. Some meals or drinks in the menu contains likes 
### Post:
1. A post mentioned restaurants
2. Post contains comments
### Association:
1. List of restaurant has likes
2. Restaurant has comments
3. Post has comments
4. Menu contains like

