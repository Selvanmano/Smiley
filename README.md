# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 11.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
<head>
    <title> Smile</title>
</head>
<body bgcolor="black">
<center>
<canvas id="myCanvas" width="780" height="700">
</canvas>
<script>

var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");

ctx.beginPath();
ctx.arc(370, 290, 200, 0, 2*Math.PI);
ctx.fillStyle = "skyblue";
ctx.fill();
ctx.lineWidth = 3;
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(300, 200, 35, 0, 2*Math.PI);
ctx.fillStyle = "white";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(450, 200, 35, 0, 2*Math.PI);
ctx.fillStyle = "white";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(300, 200, 15, 0, 2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();
ctx.arc(450, 200, 15, 0, 2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();

ctx.arc(368, 350, 90, 0, Math.PI);

ctx.fillStyle = "red";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();
ctx.font = "bold 50px Arial";
ctx.fillStyle = "yellow";
ctx.fillText("SELVANMANO.S", 250, 600);

</script>
</center>
</body>
</html>
```


## OUTPUT
![alt text](<Screenshot (152).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
