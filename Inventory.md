# Inventory
#### **Authors:** Roman Pena
---
#### The Inventory has its own page and is accessible from the dashboard via the navigation bar's inventory button. The inventory features a centered display showcasing a user's food items. Outside of the inventory display there are also drop down notifications available on the inventory page and two forms. The Add to Inventory Form allows for users to add food items to their inventory while the Consumed/Spoiled Form allows for users to remove food from their inventory while marking it as either consumed or spoiled.

## Inventory Display
The Inventory Display allows the user to view food items in their inventory. It has two toggleable modes: calendar view and list view. In calendar view the user's food items will be displayed in a calendar on the day they expire. The current day will be highlighted. Upon hovering over the item in calendar view the user will be able to see the quantity of the food item. Comparitively in list view, all food items will be listed under the day they expire which will be shown as both "month day, year" format and the specific day of the week. In list view the food item quantity is display next to the food item name. calendar view and list view both make use of food item color coding. If an item is within 7-4 days of spoiling it will be colored yellow, within 3 days it will be colored red, already spoiled items will be colored grey, and fresh items will be colored green. 


<div style="display: flex; align-items: flex-start; gap: 20px;">
    <div style="text-align: center;">
        <img src="./ScreenShots/calendarView.png" alt="An image of the calendar view">
        <p><em>Image of calendar view</em></p>
    </div>
    <div style="text-align: center;">
        <img src="./ScreenShots/listView.png" alt="An image of the list view">
        <p><em>Image of list view</em></p>
    </div>
</div>

## Add to Inventory Form
The Add to Inventory form allows users to enter the item name, item quantity, purchase date, where the item will be stored, and if they are open to sharing the item with their shelf friends. LivelyShelfs uses this information to estimate the spoiliage date of food items and then uploads them on to the inventory display. The Add to inventory form can be opened by clicking on the Add to Inventory Button.

<div sytle="display: flex; align-items: flex-start;:">
    <div style="text-align: center;">
        <img src="./ScreenShots/ATIbutton.png" alt="An image of the Add to Inventory form">
        <p><em>Image of the Add to Inventory button</em></p>
    </div>
</div>

Item name, purchase date, and item storage are all manually entered via text input. Item quantity can be manually entered or cycled through using arrow buttons on the right side of the input box. Share status is a opt in checkbox.

Upon completeing the form users can click submit in order to add a food item to their inventory or cancel at any time to exit the form. 

<div sytle="display: flex; align-items: flex-start;:">
    <div style="text-align: center;">
        <img src="./ScreenShots/addToInventoryForm.png" alt="An image of the Add to Inventory form">
        <p><em>Image of the Add to Inventory form</em></p>
    </div>
</div>

## Consumed/Spoiled Form
The Consumed/Spoiled form allows users to remove food items from their inventory and is brought up by clicking on the Consumed/Spoiled form button.

The form features a drop down menu that allows the user to select from any of the food items currently in their inventory. They can the chose the quantity of food item that has been used, similar to the Add to Inventory form, quantity can be manually entered or cycled through via arrow buttons. 

To complete form submission users can click on either the consumed or spoiled button depending on if they used the food item before it went to waste. LivelyShelfs makes use of this information for predictive waste analysis. The form can be cancelled at any time by clicking the cancel button.


<div sytle="display: flex; align-items: flex-start;:">
    <div style="text-align: center;">
        <img src="./ScreenShots/consumedSpoiled.png" alt="An image of the Consumed/Spoiled Form">
        <p><em>Image of the Consumed/Spoiled form</em></p>
    </div>
</div>