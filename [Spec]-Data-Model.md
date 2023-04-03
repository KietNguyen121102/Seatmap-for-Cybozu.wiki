# Overview
- MongoDB is used to store data.
- The collection Seatmap :
  - Users: stored data all users.
  - Maps: stored data of the map like: name, width, height, layout

# Data Items

## Users

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-9c27e8c1-7fff-7df3-dc50-17f8a3a9875f"><div dir="ltr" style="margin-left:36pt;" align="left">

Associated Data | Description | Format
-- | -- | --
_id | Identifier code | Auto generate string
username | Name of user uses to login | String
password | Password | String
fullname | Full name of user | String
role | Used to know the role of the user and department which user belongs to (thanks to that we can arrange seats in the department ). | Can be:<br/> - “admin” if this is an account Admin <br/> - “hr” if this is an account of an employee (belongs to HR) <br/> - “dv” if this is an account of an employee (belongs to developer). <br/>- "qa" if this is an account of a QA.
image | User avatar | String (link of a photo)

</div></b><!--EndFragment-->
</body>
</html>

## Maps

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-148b8976-7fff-eb24-e637-e6cef0375258"><div dir="ltr" style="margin-left:36pt;" align="left">

Associated Data | Description | Format
-- | -- | --
_id | Identifier code | Auto generate string
name | Name of map | String
height | Row of map | Number
width | Column of map | Number
layout | An array to stored layout of seatmap (which  is mentioned below) | Array
capacity | The maximum capacity of the map. | Number

</div></b><!--EndFragment-->
</body>
</html>

## Layout (filed in map): is an array, one element is an object which will be of the format

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7777ee9c-7fff-7d8f-9f85-4551c1f64cb8"><div dir="ltr" style="margin-left:36pt;" align="left">

Associated Data | Description | Format
-- | -- | --
x | X-axis in coordinates | Number
y | Y-axis in coordinates | Number
w | Width of position seat | Number
h | Height of position seat | Number
i | Key of tag when rendering | String
static | To know this in a seat or not | Boolean
idUser | The value of _id employee which have a seat here | String

</div></b><!--EndFragment-->
</body>
</html>