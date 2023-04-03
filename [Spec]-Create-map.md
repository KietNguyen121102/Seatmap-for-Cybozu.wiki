> PBI SeatMap-6
>
>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b5890f35-7fff-12aa-a229-204970b3fdfa"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Term</span></h1><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Description
-- | --
Seat | The position which can be arranged for an end-user.
Maximum of seats | The maximum capacity of the map.

</div></b><!--EndFragment-->
</body>
</html>

# Add 

|      Site position   |     Home           |
| :-----------: |:-------------:|
|    Screen-1   | <img src="https://user-images.githubusercontent.com/99491229/183618102-c1f3e1e6-45db-4d3b-a476-29c10d576706.png" width="550" />    |
|      Site position   |     Home > Create Map |
|    Screen-2   | <img src="https://user-images.githubusercontent.com/99491229/183620115-c5364642-a859-40d3-b763-4103ec086663.png" width="550" />    |
|     Word management      |         | 

# Summary
- Admin creates new maps.


# Item descriptions	
- Item 1: Creates a new map button.
- Item 2: Name of map text field.
- Item 3: Row number of map text field.
- Item 4: Column number of map text field.
- Item 5: Value text field (based on the columns and row the system will recommend a seat number correspondingly, we can change this value).
- Item 6: Save button.


# Operations
- When Item 1 is clicked: Redirect Screen-2.
- When Item 2 is focused: the end-user enters a name for the map in the text field.
    - **Client validation:**
        - If the user leaves the Item 2 blank, E001 error will be displayed below the text field.
        - If the number of characters is greater than 100 characters error will be E002 error displayed 
          below the text field.



- When Item 3 is focused, the end-user enters a number of rows for the map in the text field.
     - **Client validation:**
       - If the end-user leaves the Item 3 blank, the default value is set to 3.
       - If the end-user tries to enter a non-numeric value E003 error will be displayed below the text 
         field.
       - If the end-user tries to enter a negative number, E004 error will be displayed below the text field.

- When Item 4 is focused, the end-user enters a number of columns for the map in the text field.       
     - **Client validation:**     
       - If the end-user leaves Item 4 blank, the default value is set to 3.
       - If the end-user tries to enter a non-numeric value E003 error will be displayed below the text field.
       - If the end-user tries to enter a negative number, E004 error will be displayed below the text field.

- When Item 5 is focused, the end-user can change the value of the map.
     - **Client validation**:
       - If the end-user leaves Item 5 blank, the default value is set to the value of row x column.
       - If the end-user tries to enter a value greater than the maximum capacity of the map,  E005 error will be displayed below the text field.
       - If the end-user tries to enter a non-numeric value E003 error will be displayed below the text field.
       - If the end-user tries to enter a negative number, E004 error will be displayed below the text field.


- When Item 6 is clicked: Save value entered above to create a new map.
    - If saving completely, the screen will be redirected and shown in the list map in Screen-1.

    - **Server validation**:
      - At the server side, the values of the Item 1 to Item 6 are checked again with the client's condition.
      - If case is failed, the pop-up appears with the corresponding message.



# Error

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3467b9ea-7fff-0e07-0ac0-b112a959538a"><div dir="ltr" style="margin-left:0.75pt;" align="left">

Error code | Error message | Occur Condition | Note
-- | -- | -- | --
E001 | The name field is required. | When the end-user does not enter value. |  
E002 | Request string 8-30 input characters. | When the end-user enters too many characters. |  
E003 | Invalid input value. | When the end-user enters a character, not a number. |  
E004 | Wrong input value. | When the end-user inputs a number which is not a natural number or a negative number. |  
E005 | Error out of range. | When the end-user enters a value greater than the capacity of the map. |  

</div></b><!--EndFragment-->
</body>
</html>