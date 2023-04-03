> PBI SeatMap-6
>
>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b5890f35-7fff-12aa-a229-204970b3fdfa"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Term</span></h1><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Description
-- | --
End-user | The user who directly uses this function


</div></b><!--EndFragment-->
</body>
</html>

# Add 

|      Site position   |     Home           |
| :-----------: |:-------------:|
|    Screen-1   | <img src="https://user-images.githubusercontent.com/99491229/183623633-c30f7711-85a1-4353-84e6-96fea046596c.png" width="550" />    |
|      Site position   |     Home > Create Map |
|    Screen-2   | <img src="https://user-images.githubusercontent.com/99491229/183623847-45b6ad93-1ab0-4bc1-8e72-bdcd5411ef2f.png" width="550" />    |
|     Word management      |         | 

# Summary
- When a user uses Create-user, they can add a new user into the current employee list by clicking on the Add Employee button (Item 1)



# Item descriptions	
- Item 1: Add Employee button.
- Item 2:  Employees list. 
- Item 3: Full-name text field.
- Item 4: Full-name error area. This Item is hidden by default.
- Item 5: Role dropdowns.
- Item 6: Role error area. This Item is hidden by default.
- Item 7: Username text field.
- Item 8: Username error area. This Item is hidden by default.
- Item 9: Password text field.
- Item 10: Password error area. This Item is hidden by default.
- Item 11: Current avatar field. 
- Item 12: Change avatar button.
- Item 13: Server error area. This Item is hidden by default.
- Item 14: Close button.
- Item 15: Save button.
- Item 16: Cancel button.



# Operations
- When Item 3 is focusing, the end-user can input text of the full-name user needs to create.
     - This field has a limitation character: min 10 characters; max: 100 characters
- When Item 5 is focusing, the end-user can input the Role the end-user needs to create.
    - There are 3 choices:
        - Dev
        - HR
        - QA
- When Item 7 is focusing, the end-user can input the username the end-user needs to create.
    - This field requires more than 8 characters. 
- When Item 9 is focusing, the end-user can input the password the end-user needs to create.
    - This field requires more than 8 characters. 
- Item 11: default, the avatar user is the default photo:

- When Item 12 is clicked:
    - The end-user can change the avatar user. 
    - Max capacity is 5 MB. 
- When Item 14 is clicked:
    - It returned to the Screen-1, canceling the entered data (if any). 
- When Item 15 is clicked:
    - If Item 3, Item 5, Item 7, Item 9 match their own requirements:
        - The new employee will be saved with the information members entered in Item 3, Item 5, Item 7, Item 9. 
        - Item 15 will be disabled. 
        - It returned to Screen-1.
        - Information about new employees will be updated to Item 2.
    - Error cases with client (inline error message):
        - If Item 3 has an empty or over-range required character, error 001 will be thrown at Item 4.
        - If Item 5 is empty, error 002 will be thrown at Item 6.
        - If Item 7 has an empty or over-range required character, error 003 will be thrown at Item 8. 
        - If Item 9 has an empty or over-range required character, error 004 will be thrown at Item 10
    - Error cases with client server:
        - If Item 3 has an empty or over-range required character, error 001 will be thrown at Item 13.
        - If Item 5 is empty, error 002 will be thrown at Item 13.
        - If Item 7 has an empty or over-range required character, error 003 will be thrown at Item 13. 
        - If Item 9 has an empty or over-range required character, error 004 will be thrown at Item 13. 
        - If Item 12 over-range required capacity, error 005 will be thrown at Item 13
        - If the database can't add a new employee, error 006 will be thrown at Item 13. 
- When Item 16 is clicked:
    - It returned to the Screen-1, canceling the entered data (if any). 



# Error

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3467b9ea-7fff-0e07-0ac0-b112a959538a"><div dir="ltr" style="margin-left:0.75pt;" align="left">


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-97ea7f70-7fff-f2a6-5256-e6357c971cee"><div dir="ltr" style="margin-left:0pt;" align="left">

Error code | Error message | Occur Condition | Note
-- | -- | -- | --
001 | Full-name requires from 10 to 100 characters | When the end-user input full-name over-range required character. |  
002 | Role can not be empty | When the end-user does not choose a role. |  
003 | Username requires at least 8 characters | When the end-user input username over-range the required character. |  
004 | Password requires at least 8 characters | When the end-user input password over-range the required character. |  
005 | The file upload must have capacity less than 5 MB | When the end-user uploads over-range  required capacity. |  
006 | The database can't add a new employee | When the database can't add a new employee, |  

</div></b><!--EndFragment-->
</body>
</html>

</div></b><!--EndFragment-->
</body>
</html>