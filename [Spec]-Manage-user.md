> **SeatMap-3**
>
> Administrator has access to this screen and edit employees list.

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

# Add new employee

|      Site position   |     Home > Manage user          |
| :-----------: |:-------------:|
|    Screen-1 | <img src="https://user-images.githubusercontent.com/62456790/182799176-90384ff9-5268-479a-9349-37bdf1d90246.png" width="550" />    |
|    Screen-2 | <img src="https://user-images.githubusercontent.com/62456790/182802377-c048562b-edc4-4313-b991-99f06357290f.png" width="550" />    |
|     Word management      |         |

# Summary
A feature where the admin can make simple adjustments to the employee list such as viewing, editing, and deleting members. 
# Item descriptions
- Item 1: Employees list.
- Item 2: Employee information field.
- Item 3: Current avatar field. 
- Item 4: Current name field. 
- Item 5: Edit employee button.
- Item 7: Remove employee button.

# Operations
- Item 1: This field will display all the current employees of the system
- Item 2: Show basic information and actions that can be used by end-user
- Item 3: Show current avatar of each employee
- Item 4: Show current name of each employee
- When Item 5 is clicked:
  - Navigate to Screen-2, its functions are the same as Create employee [[Spec] Create user](https://github.com/cvn-intern/Coffeein-Seatmap/wiki/%5BSpec%5D-Create-user)
  - Afterwards, changed information will be saved to the Database, which will be immediately updated at Item 2.
  - Error cases with server:
    - If the changed information cannot be saved to Database, a pop-up will appear with error E001 will be thrown : </br>
    <img src="https://user-images.githubusercontent.com/99491229/179871841-657e2d47-7d96-4ec3-b100-9adec8faab07.png" width="350" />
- When Item 6 is clicked:
  - Delete employee from Item 2
  - After that, the change will be saved to the Database and immediately updated in Item 2.
  - Error cases with server:
    - If the changed information cannot be saved to Database, a pop-up will appear with error E001 : </br>
    <img src="https://user-images.githubusercontent.com/99491229/179871841-657e2d47-7d96-4ec3-b100-9adec8faab07.png" width="350" />
# Error
<html>
<body>
<!--StartFragment--><b id="docs-internal-guid-35e27661-7fff-7769-4880-e1f0ef8193f0"><div dir="ltr" style="margin-left:0pt;" align="left">

Error code | Error message | Occur Condition | Note
-- | -- | -- | --
E001 | Database can't save | When the server can't save the changed information |  

</div></b><!--EndFragment-->
</body>
</html>