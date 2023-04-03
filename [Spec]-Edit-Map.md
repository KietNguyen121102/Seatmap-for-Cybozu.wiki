> **SeatMap-12**
>
> Administrator has access to this screen and edit map list.

# Term
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-065fb2b9-7fff-4341-7ed8-20e63991a920"><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Description
-- | --
End-user | The user who directly uses this function.

</div></b><!--EndFragment-->
</body>
</html>

# Edit Map

|      Site position   |     Home > Manage user          |
| :-----------: |:-------------:|
|    Screen-1 | <img src="https://user-images.githubusercontent.com/99491229/180964232-6a98be68-ec4e-468c-8d1f-cd47c50a0201.png" width="550" />    |
|      Site position   |     Home > Manage user > Updating          |
|    Screen-2 | <img src="https://user-images.githubusercontent.com/62099114/181176441-16604b71-0cb5-4f0d-b824-1c999c012554.png" width="550" />    |
|     Word management      |         | 

# Summary
- Admin manages and updates maps.

# Item descriptions
- Item-1: List map item
- Item-2: Map item view
- Item-3: Map-edit view
- Item-4: Add user
- Item-5: Add static area 
- Item-6: Edit map name
- Item-7: Edit map width
- Item-8: Edit map height
- Item-9: Edit map max-seat
- Item-10: Save button

# Operations
- Item-1 shows the list of existing maps in the database. Each item of the list is an instance of a map. 
- Item-2 allows the user to view the seat-map data of the selected map item (only read, can’t modify). Item-2 appears when clicking on item 1.
- Item-3 is where the edit data of the seat-map item is displayed. Item-3 appears when double clicking on item 1. 
  - **Client validation**:
    - When users drag a new seat and drop it on item-3 while the number of  seats on item-3 is equal to max-seat. A message error EM001 while appear at the top-right corner in 3 second
- Drag item-4 and drop it on item-3 to add a new seat to the cursor position on item-3. The seat represents a position to allocate employees. Cannot drop 2 seats in the same position on the map. Cannot drop a seat in the same position with a static area on the map
- Drag item-5 and drop it on item-3 to add a new static area to the cursor position on item-3. The static area represents a wall, walkway,...
- When Item-6 is focused: the end-user enters a name for the map in the text field.
  - **Client validation**:
    - If the number of characters is greater than 100 characters error will be E002 error displayed below the text field.
- When Item-7  is focused, the end-user enters a number of cols for the map in the text field.
  - **Client validation**:
    - If the end-user leaves the Item 3 blank, the default value is set to 3.
    - If the end-user tries to enter a non-numeric value E003 error will be displayed below the text field.
    - If the end-user tries to enter a negative number, E004 error will be displayed below the text field.
    - If width less than minimum-width of the map error EM002 will appear (minimum-width is the y index of the seat closest to the bottom edge)
- When Item-8  is focused, the end-user enters a number of rows for the map in the text field.
  - **Client validation**:
    - If the end-user leaves the Item 3 blank, the default value is set to 3.
    - If the end-user tries to enter a non-numeric value E003 error will be displayed below the text field.
    - If the end-user tries to enter a negative number, E004 error will be displayed below the text field.
    - If height less than minimum-height of the map error EM003 will appear (minimum-height is the y index + 1 of the seat closest to the bottom edge)

- When Item-9 is focused, the end-user can change the value of the max-seat.
  - **Client validation**:
    - If the end-user leaves Item 5 blank, the default value is set to the value of (row x column)/2.
    - If the end-user tries to enter a value greater than the maximum capacity of the map, E005 error will be displayed below the text field.
    - If the end-user tries to enter a non-numeric value E003 error will be displayed below the text field.
    - If the end-user tries to enter a negative number, E004 error will be displayed below the text field.
    - If the end-user tries to enter a number greater than (Width* Height) - (Width + Height)* 2 + 4, error will be E005 error displayed below the text field.
    -If the end-user tries to enter a number less than the current number of seats, error EM001 will be appear

# Error
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-af9683f2-7fff-015c-dccb-85e7a42ad76f"><div dir="ltr" style="margin-left:0pt;" align="left">

Error code | Error message | Occur Condition | Note
-- | -- | -- | --
EM001 | Out of range Max seats | When user drag a new seat and drop it on item-3 while the number of seat on item-3 is greater max-seat |  
EM002 | Seats out of range height | When the user changes the height field to a number less than the minimum-height|  
EM003 | Seats out of range width | When the user changes the width field to a number less than the minimum-width|  

</div></b><!--EndFragment-->
</body>
</html>