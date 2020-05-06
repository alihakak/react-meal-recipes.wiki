**Welcome to the react-meal-recipes wiki!**

In this ReactJS APP we display a category of meals with variety of selections and recipe for each food.

### Application Structure 
In this app We have below folders/structure: 
 - Containers - Wraps the components and are rendered in the `<APP/>` Root. 
 - Components - Consist components which are responsible to receive data and display the screens.
 - Utils - Functionalities are included in this folder
 - API - For connecting to APIs , we have three API calls. 
 - Resources - Supposed to have strings for each element. _there are still some in line strings which should be moved to the resources file._

### Pages (Paths)

 - Home page - Category List is the entry point to the application, on the home page we show the Food Categories. 
 - Category Page - List of the meals will show up here.
 - Recipe Page - Meal Recipe with Video and instructions. 
 - Navigation is same colour as the previous page was: eg. Categories | Breakfast , Categories hover is purple.
### Notes

 1. Component structure has capacity for improvement to break down and extract more reusable components.
 2. For each section there are a few test methods written 
 3. Some Videos do not load from YouTube on localhost , also there are some warnings related to it. 

## Visuals 

 ### Home Page

 - Displays list of foods category: 

 ![Main Page](http://digicode.ca/meal-recipe/wikiImages/mainPage.png)



### Meals Page

 - Displays list of meals in each category

![Category Page](http://digicode.ca/meal-recipe/wikiImages/categoryPage.png)

### Meal Recipe 

 - Displays the instructions, video and ingredients to prepare the meal

 ![Recipe Page](http://digicode.ca/meal-recipe/wikiImages/recipePage.png)