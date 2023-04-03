> PBI SeatMap-1
>
>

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

# Login

|      Site position   |     Main |
| :-----------: |:-------------:|
|    Screen-1   | <img src="https://user-images.githubusercontent.com/99491229/182288617-6c5eca26-8700-4252-ad6b-230690c2d979.png" width="550" />    |
|      Site position   |     Main > Login |
|    Screen-2   | <img src="https://user-images.githubusercontent.com/99491229/182288668-b5c9e060-33ee-4a00-b2c6-71d414114219.png" width="550" />    |
|     Word management      |         | 

# Summary
- End-users can login to use this product. 

# Item descriptions
	
- Item 1: Login button.
- Item 2: Username text field.
- Item 3: Username error area. This Item is hidden by default.
- Item 4: Password text field.
- Item 5: Password error area. This Item is hidden by default.
- Item 6: Login confirm button.
- Item 7: Back button.

# Operations
- When Item 1 is clicked:
  - Redirect Screen-2
- When Item 2 is focused, the end-user can input their username.
- When Item 4 is focused, the end-user can input their password. 
- When Item 6 is clicked:
  - If username and password match with the username and password in User-data in server:
    - Redirect Home-Screen
  - Error cases with server:
    - If username and password don't match with the username and password in User-data in server:
    - The pop-up appears with the corresponding message (L001).<br/>
    ![login-3](https://user-images.githubusercontent.com/99491229/178697191-d983e5d1-8cef-48bd-96fe-12b016e806a0.png)

  - Error cases with client:
    - If Item 2 has an empty, error L002 will be thrown at Item 3.
    - If Item 4 has an empty, error L003 will be thrown at Item 5.
- When Item 7 is clicked:
  - Return to Screen-1
# Error

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-49ebed94-7fff-50b0-5534-d6d978fe6929"><div dir="ltr" style="margin-left:0.75pt;" align="left">

Error code | Error message | Occur Condition | Note
-- | -- | -- | --
L001 | Username or password is incorrect | When the end-user input username or password incorrect |  
L002 | You must enter your username. | When the end-user does not enter their username. |  
L003 | You must enter your password. | When the end-user does not enter their password. |  

</div></b><!--EndFragment-->
</body>
</html>


