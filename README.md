# Ex.06 Design of a Standard Calculator
## Date:24.11.2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Documentr</title>
 <style>
    .calc{
        height:400px;
        width:300px;
        border:2px solid rgb(0,0,29);
        background-color:rgb(188,182,182);
        border-radius:20px;
        text-align:center;
        padding:20px;
    }

    #cal{
        height:30px;
        width:200px;
        text-align:right;
        font-weight:bold;
        font-size:15px;
        margin-bottom:20px;
    }

    .row{
        display:flex;
        justify-content:center;
    }

    input[type="button"]{
        height:40px;
        width:40px;
        font-size:12px;
        margin:10px;
    }

    input[value="C"]{
        background-color:red;
        color:white;
    }input[value="="]
{
    background-color:green;
    color:white;
}
</style>
</head>
<body>
    <div class="calc">
        <hi>Simple Calculator</hi>
      <input type="text" id="cal" placeholder="0">
      <div class="row">
        <input type="button" value="1" onclick=" cal.value+='1'">
        <input type="button" value="2" onclick=" cal.value+='2'">
        <input type="button" value="3" onclick=" cal.value+='3'">
        <input type="button" value="+" onclick=" cal.value+='+'">
      </div>
      <div class="row">
        <input type="button" value="4" onclick=" cal.value+='4'">
        <input type="button" value="5" onclick=" cal.value+='5'">
        <input type="button" value="6" onclick=" cal.value+='6'">
        <input type="button" value="-" onclick=" cal.value+='-'">
      </div>
      <div class="row">
        <input type="button" value="7" onclick=" cal.value+='7'">
        <input type="button" value="8" onclick=" cal.value+='8'">
        <input type="button" value="9" onclick=" cal.value+='9'">
        <input type="button" value="*" onclick=" cal.value+='*'">
      </div>
      <div class="row">
        <input type="button" value="0" onclick=" cal.value+='0'">
        <input type="button" value="=" onclick=" cal.value=eval(cal.value)">
        <input type="button" value="C" onclick=" cal.value=''">
        <input type="button" value="/" onclick=" cal.value+='/'">
      </div>
    </div>

</body>
</html>
```

## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/25a72525-2d4f-4882-8135-0dfec99b288a" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
