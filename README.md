Node 04 Assignment - Nam Nguyen

For this assignment, I updated the index.html to show the car table with the Brand, Year, Make, and Color as requested. 

To solve the problem of deleting and updating:
- I added a deleteCar function that uses fetch to tell the server to remove a car by its ID. After it deletes, it calls loadCars again to refresh the table so the car disappears.
- For the update, I used prompts to ask the user for the new car info. It then sends a PUT request to the server to save those changes and updates the table.

Screenshots are included in the folder.

![Initial Table](01.png)
![Update Prompt](02.png)
![Table After Delete](03.png)