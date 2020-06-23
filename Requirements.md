# Software Requirements Documentation

## Glossary

**User:** A guest or a member.

**Guest:** An unregistered user of the system.

**Member:** A consumer user or a provider user registered to the system.

**Consumer:** A currently logged in user who had registered to the system as a consumer.

**Provider:** A currently logged in user who had registered to the system as a food provider.

**Admin:** A privileged user who receives reports about recipes and comment, and can also remove the reported content.

**Food item:** Raw food, packaged food, cooked meal, ready foods.

**Ingredients:** All edible substances used in the making of a food item.

**Recipe:** A list of ingredients alongside their ratios, and a guide to prepare a meal.

**Menu:** A list of food items.

**Nutritional information:** Information listing all the nutrition facts such as the macronutrients and micronutrients with their amount and ratio, with the calories contained in a food item.

**Macronutrients:** Carbohydrates, fats, and proteins.

**Micronutrients:** Minerals, vitamins, and water.

**Nutritional intake:** Amount of calories, macronutrients and micronutrients consumed with a food item.

## Functional Requirements

1. **Register, Login, and Logout**

    1.1. A guest user shall be able register to the system by choosing their user type (consumer or provider) along with an e-mail, a pseudo-name, and a valid password to become a member.

    1.2. A member shall be able to login with the email and password they had registered.

    1.3. A member shall be able to change their password using their e-mail address and old password.

    1.4. A member shall be able to change their password via a link sent to their registered e-mail by the system.

    1.5. A logged-in member shall be able to logout.

2. **Search**

    2.1. A user shall be able to search ingredients and recipes.

        2.1.1. A user shall be able to search ingredients by name.

        2.1.2. A user shall be able to search recipes by name and based on ingredients.

        2.1.3. A consumer shall receive warnings in the search results based on their allergies and dietary restrictions.

    2.2. A user shall be able to search locations of providers based on a food item.

3. **Follow**

    3.1. A consumer shall be able to follow another consumer or a provider.

4. **Like and Unlike**

    4.1. A consumer shall be able to like or unlike food items, recipes or menus.

5. **User Profile**

    5.1. All members shall have a profile page.

        5.1.1. A provider profile shall contain information about their e-mail address and location.

        5.1.2. A consumer profile shall contain information about their e-mail address, birthday, favourite foods, likes, allergies and dietary restrictions.

    5.2. A member shall be able to edit the information in their profile.

    5.3. A profile shall have configurable privacy settings.

        5.3.1. A profile shall be set to private as default. In that case, no information shall be visible to other members.

        5.3.2. A member shall be able to set the information in their profile to be public to all members or public to their followers. In that case, their information shall be visible to other members based on their choice.

6. **Homepage**

    6.1. A member shall have a homepage listing all their recipes and menus.

7. **Posts**

    7.1. **View Recipes and Menus**

        7.1.1. A user shall be able to view recipe details, comments on those recipes, and the nutritional information for any recipe.

        7.1.2. A user shall be able to view menu details and the nutritional information for any menu.

    7.2. **Create Recipes and Menus**

        7.2.1. A member shall be able to create recipes by entering a description, a list of ingredients along with their ratio, a list of directions to follow in order to prepare the recipe, a level of difficulty, preparation time, and optionally an image.

        7.2.2. A member shall be able to create menus grouping a number of food items.

    7.3. **Edit Recipes and Menus**

        7.3.1. A member shall be able to edit the recipes and menus they had created.

    7.4. **Tagging Recipes**

        7.4.1. A member shall be able to tag their own recipe by entering a user-defined label and a unique ID for the related Wikidata item.

    7.5. **Comments**

        7.5.1. A member shall be able to make a comment under a recipe.

        7.5.2. A member shall be able to remove their comment.

8. **Tracking Nutritional Intake**

    8.1. A consumer shall be able to view their daily nutritional intake as food items and their nutritional information based on a calendar date.

    8.2. A consumer shall be able to track their daily nutritional intake by entering food items for a chosen date.

    8.3. A consumer shall be able to edit their daily nutritional intake by changing the food items entered for a chosen date.

9. **Report**

    9.1. A member shall be able to report recipes and comments.

    9.2. An admin shall be able to remove remove reported recipes and comments.

### System Requirements

1. **Posts**

    1.1. The system shall calculate the nutritional information of a recipe based on the type and ratio of the ingredients. This information shall be visible with the recipe.

    1.2. The system shall calculate the nutritional information of a menu based on the nutritional information of each food item defined in the menu.

    1.3. The system shall publish the recipes and menus created by members.

        1.3.1. The system shall make all recipes and menus visible to users by search and recommendations.

        1.3.2. The system shall add the recipes and menus created by a user to their homepage.

        1.3.3. The system shall add the recipes and menus created by a user to their followers' homepages.

2. **Tracking Nutritional Intake**

    2.1. The system shall calculate the nutritional intake of a user on a specific date by adding up the nutritional value of each food item entered for that date.

3. **Search**

    3.1. The system shall add warnings for the search results if the user have any allergies or dietary restrictions.

4. **Recommendations**

    4.1. The system shall provide generic recipe recommendations to guests based on the popularity of the recipes in the system, such as the number of likes for the recipe.

    4.2. The system shall provide member-specific recipe recommendations to members based on their allergies, dietary restrictions, the members they follow and their likes.

5. **Statistics**

    5.1. The system shall provide statistics to the members on the content they created. This report shall contain information about the number of likes for their recipes and menus, alongside information about the number of followers they have.

    5.2. The system shall provide statistics to the members on the system use with information such as the number of registered users in the system and the number of all users of the system.

6. **Report**

    6.1. The system shall inform the admin about the recipes and comments reported by the members.

## Non-Functional Requirements

1. **Supportability**

    1.1. The system shall be available as a web application.

        1.1.1 The system web interface shall be supported by Google Chrome Web Browser on computers.

    1.2. The system shall provide an API for the services provided by this application.

2. **Language Support**

    2.1. The system web interface language shall be English.

    2.2. The user content language in the system shall be English.