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

2. A user shall be able to login with the email and password they had registered.

3. A user shall be able to change their password using their e-mail address and old password.

4. A user shall be able to change their password via a link to their registered e-mail in case they forget it.

5. A user shall be able to logout.

6. A guest user shall not be able to see any content beyond the registration/login page.

### User Requirements
1. A user (consumer or provider) shall be able to create menus and recipes.

2. A consumer user shall be able to save items including recipes, ready food and ingredients that they are interested in to their private space.

3. A consumer user shall be able to like/dislike food items, recipes and menus.

4. A consumer user shall be able to choose their allergies and dietary restrictions from a list provided to them.

5. A consumer user shall be able to track their nutritional intake by choosing food items, recipes and menus from a list provided to them.

6.	A consumer user shall be able to follow another consumer user or a provider user.

7.	A consumer user shall be able to browse ingredients, recipes, menus, food items.

8. A consumer user shall be able to search and advanced search ingredients and recipes.

9. A user shall be able to communicate with other users through a comments section. A user shall be able to add a comment.

10. A consumer user shall have a profile page containing their favourite food, likes and dislikes, allergies and dietary restrictions.

11. A provider user shall be able to publish daily and monthly menus linked with the nutritional information.

### System Requirements

1. The system shall calculate the nutritional value of a recipe based on its ingredients.

2. The system shall provide a warning to the user in their query results about their allergies and dietary restrictions. 

3. The system shall provide a list to the user for what they have eaten in order to track their nutritional intake.

4. The system shall provide a contents page for any food item.

5. The system shall require ingredients and their ratios to be specified for recipes, food items for the menus.

6. The system shall recommend users ingredients, recipes, locations to eat at based on their preferences, restrictions and food social network. 

7. The system shall provide providers with reports on user feedback associated with their food. 

8. The system shall provide API for these services.

## Non-Functional Requirements
### Availability

1. The system shall be available 99% of the time.

### Supportability

1.	The system web interface shall be supported by Google Chrome Web Browser on computers.
