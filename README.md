# Z-Prefix Inventory App

By Emilio Roybal

## Description

The purpose of this app is to help keep track of inventory of any type of organization. It allows the user to create an "Inventory Manager" account that gives them the power to create, edit, and delete their items in the inventory. They can set the name, description, and quantity of the item as well as their first name, last name, username, and password. Visitors to the app without an account can view all items in the inventory. Inventory managers can see the same but they also have the option to filter the inventory for just the items they have created.

The app is currently seeded with data for a computer parts store.

## Installation

To install the app, ensure you have Docker installed on your computer. 

In the root directory, duplicate the '.env.example' file and rename it to '.env'. Adjust the env variables in the new file to whatever you see fit.

From the root directory of this project, run the following command:

```
docker compose up --build -d
```

This will build the images for the backend and frontend and run them as a docker container. You can access the application on your localhost at whatever port is specified by the FRONTEND_PORT environment variable in the .env file.

To stop and start the app, simply run the following commands from the root directory:

```
docker compose stop
```

```
docker compose start
```

## App Usage

### Registration and Login/Logout

To use the app, either register an account or login as one of the seeded inventory managers by clicking on the "Login" button in the top right corner of the screen. An example user's credentials are:

```
username: joeaverage
password: password
```

To register, click the "Register for an account" text at the bottom of the login popup. Enter the new inventory manager's first name, last name, username, and password. The app will reject any username that is already assigned to an inventory manager. Click the Submit button when all fields are filled out.

Upon clicking submit, you will be logged in and taken to an empty Inventory screen. This represents all the items that the logged in user has created (none for now). To see all items, uncheck the "Show only my items" checkbox.

To logout, simply click the "Logout" button at the top right corner of the screen next to the logged in user's username.

### Creating Items

To create an item, ensure you are logged in as any inventory manager. Click the "+ New Item" button under the "Show only my items" checkbox. This will take you to a popup that allows you to enter the item name, description, and quantity. When done, click the submit button and the item will appear in the inventory for the inventory manager and all users.

### Viewing/Editing Items

To view or edit an item, ensure you are logged in as the inventory manager who created the item. Click the item in the Inventory grid and a popup with the full information of the item will appear. To edit the item, click the "Edit Mode" button under the item's inventory manager. This will allow you to edit all of the fields of the item. After your edits, click the "Submit" button at the bottom to save your changes or go back to View Mode to cancel.

To delete the item, click the red "Delete Item" button next to the "View Mode" button. A confirmation window will pop up so click "Yes" to confirm. The item will then be deleted from the entire inventory and no user will be able to view it again. This is permanent.

### Uninstallation

To uninstall the app, simply run the following command to remove the Docker containers and volumes. This will also wipe all data in the app:

```
docker compose down -v
```