# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07.12.2026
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
    <title>Smiley emoji</title>
    <style>
        canvas{
            border: 6px solid maroon;
            background-color: purple;

        }
    </style>
</head>
<body align="center"></body>
    <canvas id="smily" height="500" width="600"></canvas>
    <script>
        var a= document.getElementById('smily');
        var ctx=a.getContext('2d');
        ctx.beginPath();
        ctx.arc(300,250,100,0,2*Math.PI);
        ctx.fillStyle="lavender";
        ctx.fill();
        ctx.beginPath();
        ctx.arc(250,250,15,0,2*Math.PI);
        ctx.arc(350,250,15,0,2*Math.PI);
        ctx.fillStyle="black";
        ctx.fill();
        ctx.beginPath();
        ctx.arc(300,300,25,0,Math.PI);
        ctx.fillStyle="maroon";
        ctx.strokeStyle="maroon";
        ctx.fill();
        ctx.stroke();
        ctx.font = "30px Times New Roman";
        ctx.fillStyle = "white";
        ctx.fillText("Deepshika.S", 240, 400);
        ctx.fillText("26008136", 240, 440);
    </script>
</body>
</html>
```



## OUTPUT
![alt text](<Screenshot (85).png>)



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
