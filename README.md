# Ex09 Event Registration Web Application
## Date:19/12/2026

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
page 1
Index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="account" src="img/account-1.png" />
<div class="text-wrapper" >CREATE ACCOUNT</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<img class="img" src="img/rectangle-8.svg" />
<div class="text-wrapper-2" >Confirm Password</div>
<div class="text-wrapper-3" >Email Address</div>
<div class="text-wrapper-4" >Full Name</div>
<div class="text-wrapper-5" >Create Username</div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-6" >REGISTER</div></div>
</body>
</html>

global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css
.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 1285px;
  min-height: 973px;
  position: relative;
}
.iphone-pro .account {
  position: absolute;
  top: 0;
  left: 0;
  width: 1285px;
  height: 973px;
  aspect-ratio: 2.13;
  object-fit: cover;
}
.iphone-pro .text-wrapper {
  top: 39px;
  left: 207px;
  font-size: 96px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
}
.iphone-pro .rectangle {
  position: absolute;
  top: 171px;
  left: 185px;
  width: 820px;
  height: 106px;
  background-color: #65255f;
}
.iphone-pro .div {
  position: absolute;
  top: 336px;
  left: 185px;
  width: 841px;
  height: 104px;
  background-color: #63276b;
}
.iphone-pro .rectangle-2 {
  position: absolute;
  top: 482px;
  left: 185px;
  width: 841px;
  height: 97px;
  background-color: #590c6c;
}
.iphone-pro .img {
  position: absolute;
  top: 628px;
  left: 185px;
  width: 841px;
  height: 103px;
}
.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 650px;
  left: 220px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}
.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 353px;
  left: 237px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}
.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 195px;
  left: 261px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}
.iphone-pro .text-wrapper-5 {
  top: 505px;
  left: 220px;
  font-size: 48px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 438px;
  left: 220px;
  width: 79px;
  height: 2px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-4 {
  position: absolute;
  top: 796px;
  left: 398px;
  width: 434px;
  height: 106px;
  background-color: #38e893;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 825px;
  left: 499px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
styleguide.css
:root {
  --text-font-family: "Inter", Helvetica;
  --text-font-weight: 400;
  --text-font-size: 32px;
  --text-letter-spacing: 0px;
  --text-line-height: normal;
  --text-font-style: normal;
}

page2
index.html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="styleguide.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="iphone-pro">
      <img class="account" src="img/account-1.png" />
      <div class="text-wrapper">CREATE ACCOUNT</div>
      <div class="rectangle"></div>
      <div class="div"></div>
      <div class="rectangle-2"></div>
      <img class="img" src="img/rectangle-8.svg" />
      <div class="text-wrapper-2">Confirm Password</div>
      <div class="text-wrapper-3">Email Address</div>
      <div class="text-wrapper-4">Full Name</div>
      <div class="text-wrapper-5">Create Username</div>
      <div class="rectangle-3"></div>
      <div class="rectangle-4"></div>
      <div class="text-wrapper-6">REGISTER</div>
    </div>
  </body>
</html>
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
style.css
.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 1285px;
  min-height: 973px;
  position: relative;
}

.iphone-pro .account {
  position: absolute;
  top: 0;
  left: 0;
  width: 1285px;
  height: 973px;
  aspect-ratio: 2.13;
  object-fit: cover;
}

.iphone-pro .text-wrapper {
  top: 39px;
  left: 207px;
  font-size: 96px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 171px;
  left: 185px;
  width: 820px;
  height: 106px;
  background-color: #65255f;
}

.iphone-pro .div {
  position: absolute;
  top: 336px;
  left: 185px;
  width: 841px;
  height: 104px;
  background-color: #63276b;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 482px;
  left: 185px;
  width: 841px;
  height: 97px;
  background-color: #590c6c;
}

.iphone-pro .img {
  position: absolute;
  top: 628px;
  left: 185px;
  width: 841px;
  height: 103px;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 650px;
  left: 220px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 353px;
  left: 237px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 195px;
  left: 261px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-5 {
  top: 505px;
  left: 220px;
  font-size: 48px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 438px;
  left: 220px;
  width: 79px;
  height: 2px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-4 {
  position: absolute;
  top: 796px;
  left: 398px;
  width: 434px;
  height: 106px;
  background-color: #38e893;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 825px;
  left: 499px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
styleguide.css
:root {
  --text-font-family: "Inter", Helvetica;
  --text-font-weight: 400;
  --text-font-size: 32px;
  --text-letter-spacing: 0px;
  --text-line-height: normal;
  --text-font-style: normal;
}

page3
index.html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="styleguide.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="image"><img class="rectangle" src="img/rectangle-11.png" /></div>
  </body>
</html>
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}
style.css
.image {
  width: 1555px;
  height: 843px;
}

.image .rectangle {
  position: fixed;
  top: 0;
  left: 0;
  width: 1555px;
  height: 843px;
  object-fit: cover;
}
styleguide.css
:root {
  --text-font-family: "Inter", Helvetica;
  --text-font-weight: 400;
  --text-font-size: 32px;
  --text-letter-spacing: 0px;
  --text-line-height: normal;
  --text-font-style: normal;
}

```

## OUTPUT:

![alt text](image.png)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
