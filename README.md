# Ex08 Event Registration Web Application
## Date: 5.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
login page:
html
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-page" ><img class="sec-logo" src="img/sec-logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >USERNAME:</div>
<div class="div" ></div>
<div class="text-wrapper-2" >PASSWORD:</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >LOGIN</div></div>
</body>
</html>
css
class.login-page 
{
  background-color: #8ea8cf;
  width: 100%;
  min-width: 674px;
  min-height: 737px;
  position: relative;
}

.login-page .sec-logo {
  position: absolute;
  top: 20px;
  left: 29px;
  width: 616px;
  height: 124px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.login-page .rectangle {
  position: absolute;
  top: 234px;
  left: 137px;
  width: 400px;
  height: 380px;
  background-color: #b8e5eb;
  border-radius: 30px;
}

.login-page .text-wrapper {
  position: absolute;
  top: 326px;
  left: 163px;
  width: 278px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .div {
  position: absolute;
  top: 319px;
  left: 317px;
  width: 181px;
  height: 40px;
  background-color: #b7cf87;
  border-radius: 20px;
}

.login-page .text-wrapper-2 {
  position: absolute;
  top: 403px;
  left: 163px;
  width: 129px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .rectangle-2 {
  position: absolute;
  top: 395px;
  left: 317px;
  width: 181px;
  height: 42px;
  background-color: #b6c996;
  border-radius: 20px;
}

.login-page .rectangle-3 {
  position: absolute;
  top: 500px;
  left: 242px;
  width: 189px;
  height: 45px;
  background-color: #37c2bb;
  border-radius: 20px;
}

.login-page .text-wrapper-3 {
  position: absolute;
  top: 515px;
  left: 244px;
  width: 187px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #701c1ee3;
  font-size: 20px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

events-page
html
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event-page" ><div class="rectangle" ></div>
<div class="text-wrapper" >HOSTEL FEST</div>
<div class="div" >AURORA NIGHTS</div>
<div class="text-wrapper-2" >DANCING</div>
<div class="text-wrapper-3" >SINGING</div>
<div class="text-wrapper-4" >MEHANDHI</div>
<div class="text-wrapper-5" >COOKING WITHOUT FIRE</div>
<div class="text-wrapper-6" >DIGITAL ARTS</div>
<div class="text-wrapper-7" >EVENTS TO REGISTER</div></div>
</body>
</html>
css
.event-page {
  background-color: #d67878;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.event-page .rectangle {
  position: absolute;
  top: 84px;
  left: 97px;
  width: 552px;
  height: 82px;
  background-color: #549a6b;
  border-radius: 20px;
}

.event-page .text-wrapper {
  position: absolute;
  top: 103px;
  left: 227px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .div {
  position: absolute;
  top: 188px;
  left: 197px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #152b21;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper-2 {
  position: absolute;
  top: 347px;
  left: 101px;
  font-family: "Inter-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper-3 {
  position: absolute;
  top: 420px;
  left: 101px;
  font-family: "Inter-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper-4 {
  position: absolute;
  top: 506px;
  left: 101px;
  font-family: "Inter-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper-5 {
  position: absolute;
  top: 589px;
  left: 101px;
  font-family: "Inter-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper-6 {
  position: absolute;
  top: 672px;
  left: 101px;
  font-family: "Inter-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper-7 {
  position: absolute;
  top: 254px;
  left: 155px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #092715;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}
```
## OUTPUT:
![alt text](<Screenshot 2026-12-08 183509.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
