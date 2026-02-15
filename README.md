# stored-cookie-
it is basicaly a cheack box color selected in which  , when we a select a selected  box  than the background color of the body is changed 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body id="webpage">
    <h1>Select Page Back-Ground</h1>
    <input type="radio" name="bg" id="read" checked="checked" value="red" onclick="demo(this)">Read
    <input type="radio" name="bg" id="blue" checked="checked" value="blue" onclick="demo(this)">Blue
    <input type="radio" name="bg" id="green" checked="checked" value="Green" onclick="demo(this)">Green
    <script>

        window.onload =function(){
            var color = document.cookie.split("=");
            document.getElementById("webpage").style.backgroundColor = color[1];
            
            var a = document.getElementById("read");
            var b = document.getElementById("blue");
            var c = document.getElementById("green");
            if(color[1]=="read"){
                a.checked = true;
            }

            if(color[1]=="blue"){
                b.checked = true;
            }

            if(color[1]=="green"){
                c.checked = true;
            }
        }

        function demo(element){
            var color = element.value;
            document.getElementById("webpage").style.backgroundColor = color;
            document.cookie="name="+color+";expire = Mon , 30 Nov 2029 12:00:00 UTC;";
        }
    </script>
</body>
</html>
