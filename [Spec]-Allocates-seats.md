> PBI SeatMap-4
>
>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b5890f35-7fff-12aa-a229-204970b3fdfa"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Term</span></h1><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Term | Description
-- | --
Seat | The position which can be arranged for an end-user.
End-use | The user who directly uses this function.

</div></b><!--EndFragment-->
</body>
</html>

# Add new map

|      Site position   |     Login > Admin > manager         |
| :-----------: |:-------------:|
|    Screen-1   | <img src="https://user-images.githubusercontent.com/99491229/183616046-c660e772-a68d-4e05-89aa-cc4d5409bc20.png" width="550" />    |
|      Site position   |     Manager > Updating map |
|    Screen-2   | <img src="https://user-images.githubusercontent.com/99491229/183617629-c47195f0-2abd-41c6-8afb-bce78c347cae.png" width="550" />    |
|     Word management      |         | 

# Summary
- Admin allocates seats for their employee.
# Item descriptions	
- Item-1: Map item
- Item-2: Button employee list
- Item-3: List employee to allocate
- Item-4: Employee to drag
- Item-5: Seat employee allocated to
- Item-6: Pop-up Error

# Operations

- Item-1 is an instance of a map. 
  - When item-1 is clicked, users will be directed to screen 2
- When Item-2 is clicked
  - Dropdown Item-3
- When item-4 is drag
  - Client validation:
    - If an end-user drops an Item-3 on a location that doesn’t have any Item-5, Item-6 will pop-up (EA001 error)
    - If an end-user drops an Item-4 not on an Item-5., Item-6 will pop-up (EA002 error)
    - If an end-user drops an item-4 on item-5 but different role Item-6 will pop-up (EA003 error)
    - If the end user drops an employee into an already occupied seat, it will swap seat
    - If an end-user drops an Item-4 on a seat, and the user has already been in the map, it will swap seat


# Error

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-96ceab9d-7fff-3099-016f-b6448c2552d1"><div dir="ltr" style="margin-left:0pt;" align="left">

Error code | Error message | Occur Condition | Note
-- | -- | -- | --
EA001 | Invalid location | If a user drops an employee on a place where there is no seat |  
EA002 | Cannot allocate user to the static area | If a user drops an employee on a place but not a table | 
EA003 | Cannot allocate user to different role positions | If a user drops an employee on a seat but different role | 

</div></b><!--EndFragment-->
</body>
</html>