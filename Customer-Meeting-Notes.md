# Software Requirements Documentation
## Glossary
**Guest user:** An unregistered user of the system.

**User:** A consumer user or a provider user of the system. They are either consumer users or provider users.

**Consumer user:** A consumer registered to the system.

**Provider user:** A food provider registered to the system.

**Food item:** Raw food, packaged food, cooked meal, ready foods.

**Ingredients:** Nutritients of a food item.

**Recipe:** A list of ingredients alongside their ratios, and a guide to prepare a meal.

**Menu:** A list of food items.

## Functional Requirements
### Register/Login/Logout Requirements

1. A guest user shall be able register to the system with an e-mail and a valid password.

_**When is the password valid?**_
_**Are users supposed to be capable of registering with social media accounts?**_

2. A user shall be able to login with the email and password they had registered.

_**Is any additional information necessary?**_

3. A user shall be able to change their password using their e-mail address and old password.

4. A user shall be able to change their password via a link to their registered e-mail in case they forget it.

5. A user shall be able to logout.

_**Where are they redirected to?**_

6. A guest user shall not be able to see any content beyond the registration/login page.

_**Can the guests see any content aside from the register page?**_

### User Requirements
1. A user (consumer or provider) shall be able to create menus and recipes.

_**Can consumers create both as well?**_

2. A consumer user shall be able to save items including recipes, ready food and ingredients that they are interested in to their private space.
3. A consumer user shall be able to like/dislike food items, recipes and menus.

_**Can they like/dislike recipes and menus?**_

_**Can providers like/dislike?**_

4. A consumer user shall be able to choose their allergies and dietary restrictions from a list provided to them.

5. A consumer user shall be able to track their nutritional intake by choosing food items, recipes and menus from a list provided to them.

_**Food items, recipes, menus, is that correct?**_

_**Is there a way to add non-existing items as your nutritional intake for the day?**_

_**If so, can you only add items for the current date or can you do it retroactively too?**_

6.	A consumer user shall be able to follow another consumer user or a provider user.

_**Why? Will they get notifications? What is the purpose?**_

7.	A consumer user shall be able to browse ingredients, recipes, menus, food items.

_**Can they browse ingredients, recipes, menus, food items?**_

_**How to browse?**_

_**What about ready food?**_

_**What do they see when they browse? Can you click on the item and if so, what do you see?**_

_**Consumer users, not provider users, right?**_

8. A consumer user shall be able to search and advanced search ingredients and recipes.

_**What about ready food? What about menus? What about locations to eat at?**_

_**Advanced search based on what?**_

_**Consumer users, not provider users, right?**_

9. A user shall be able to communicate with other users through a comments section. A user shall be able to add a comment.

_**What kind of communication? Comments? If so, can they edit/delete comments? Comment versioning system?**_

_**Can consumers communicate with providers? Can providers communicate with each other?**_

10. A consumer user shall have a profile page containing their favourite food, likes and dislikes, allergies and dietary restrictions.

_**Should users have profile pages? If so, should they be public to everyone? And what should they contain?**_

11. A provider user shall be able to publish daily and monthly menus linked with the nutritional information.

_**Can a consumer do this too? Is this a publisher’s profile page? Do they have some other kind of profile?**_

### System Requirements

1. The system shall calculate the nutritional value of a recipe based on its ingredients.

2. The system shall provide a warning to the user in their query results about their allergies and dietary restrictions. 

_**Should there be anything special in the results related to likes/dislikes as well?**_

3. The system shall provide a list to the user for what they have eaten in order to track their nutritional intake.

4. The system shall provide a contents page for any food item.

5. The system shall require ingredients and their ratios to be specified for recipes, food items for the menus.

_**Can a user add a new ingredient?**_

6. The system shall recommend users ingredients, recipes, locations to eat at based on their preferences, restrictions and food social network. 

_**What about ready food?**_

_**How does it recommend food based on food social network?**_

7. The system shall provide providers with reports on user feedback associated with their food. 

_**Are the providers supposed to demand them or are they periodically put together by the system?**_

_**What kind of information are these reports supposed to include? Is there only one type of report? Can they be customized somehow?**_

8. The system shall provide API for these services.

_**Only API? No user interface? If there is UI, which parts should be included in the API?**_

_**For the API, what is the data type returned? Is JSON suitable?**_

## Non-Functional Requirements
### Availability

1. The system shall be available 99% of the time.

### Supportability

1.	The system web interface shall be supported by Google Chrome Web Browser on computers.

_**Supported platforms?**_

_**NOTES:**_

_**Published open nutritional information data resources?**_

_**Content and application language: Is it Turkish?**_

_**Macronutrients: proteins, fats, carbohydrates.**_

_**Micronutritions: vitamins, minerals.**_

_**What is ready food? Which ready foods? Ready food from which country?**_

_**Is it the same as packaged food? Raw food and packaged food definitions?**_

_**Are there different types of users? Customer and provider? Any other type? Moderator? Admin?**_

_**Does the user describe the recipe? Can all types of users describe a recipe?**_

_**Like/dislike all kinds of items?**_

_**Should the warnings only be shown in query results or for example when a recipe is clicked as well?**_

_**What kind of a screen do we want to see when we click on an item? (ingredients, ready food and recipe)**_

_**Can providers follow each other?**_

_**Will providers be recommended items as well? What are the differences between consumer accounts and provider accounts?**_

_**What is the role of a menu in this project? Are they needed to be included in this application or are the providers and the consumers just using this system to create their own menus outside this application?**_

_**Do users have profiles? If so, what kind of information do they entail?**_

_**How is the location information provided? How do we know where we can eat what?**_
