# Ex08 Event Registration Web Application
## Date:18.12.2026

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

Login page
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-page" ><div class="saveetha-engineering" > Saveetha Engineering College</div>
<div class="rectangle" ></div>
<div class="log-in" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; log in</div>
<img class="SEC-logo" src="img/SEC-logo-1-1.png" />
<img class="img" src="img/rectangle-2.svg" />
<div class="text-wrapper" >USERNAME :</div>
<div class="div" ></div>
<div class="text-wrapper-2" >PASSWORD :</div></div>
</body>
</html>
```
login page css
```
.login-page {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.login-page .saveetha-engineering {
  position: absolute;
  top: 92px;
  left: 48px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #ff0000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.login-page .rectangle {
  position: absolute;
  top: 630px;
  left: 23px;
  width: 356px;
  height: 66px;
  background-color: #d9d9d9;
}

.login-page .log-in {
  position: absolute;
  top: 651px;
  left: 56px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.login-page .SEC-logo {
  position: absolute;
  top: 161px;
  left: 82px;
  width: 237px;
  height: 228px;
  aspect-ratio: 1.04;
  object-fit: cover;
}

.login-page .img {
  position: absolute;
  top: 421px;
  left: 29px;
  width: 336px;
  height: 52px;
}

.login-page .text-wrapper {
  position: absolute;
  top: 435px;
  left: 56px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.login-page .div {
  position: absolute;
  top: 518px;
  left: 29px;
  width: 336px;
  height: 48px;
  background-color: #e7d2d2;
}

.login-page .text-wrapper-2 {
  position: absolute;
  top: 533px;
  left: 56px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
```
event page
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event-page" ><img class="image" src="img/image-1.png" />
<div class="rectangle" ></div>
<p class="fast-paced-tactical" ><span class="text-wrapper" >“</span>
<span class="span" >Fast-paced, tactical, and<br/> endlessly unpredictable —cricket<br/> is a true test of nerve, skill, and <br/> camaraderie. Whether you are<br/> defending a tight total or chasing<br/> down runs under pressure, every<br/> ball counts.”</span></p>
<div class="div" ></div>
<div class="text-wrapper-2" >CRICKET EVENT REGISTRATION</div>
<div class="rectangle-2" ></div>
<p class="player-team" ><span class="text-wrapper-3" >“Player &amp; Team Eligibility”<br/>&nbsp;&nbsp;&nbsp;&nbsp;<br/></span>
<span class="text-wrapper-4" >Age Requirement: Open <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to players</span>
<span class="text-wrapper-3" > aged [16 / 18]<br/></span>
<span class="text-wrapper-4" >Squad Composition: <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;minimum of </span>
<span class="text-wrapper-3" >[8 / 11]</span>
<span class="text-wrapper-4" > and<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a maximum of </span>
<span class="text-wrapper-3" >[12 / 15]<br/></span>
<span class="text-wrapper-4" >ID Verification: (Aadhaar, PAN,<br/>&nbsp;&nbsp;&nbsp;&nbsp; Voter ID, or Driving License)<br/><br/></span>
<span class="text-wrapper-3" >Registration Confirmation:</span></p></div>
</body>
</html>
```
event page css
```
.event-page {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.event-page .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 402px;
  height: 874px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.event-page .rectangle {
  position: absolute;
  top: 687px;
  left: 61px;
  width: 284px;
  height: 149px;
  background-color: #c5ccd7;
}

.event-page .fast-paced-tactical {
  position: absolute;
  top: 702px;
  left: 86px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 14px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper {
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
}

.event-page .span {
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
}

.event-page .div {
  position: absolute;
  top: 154px;
  left: 22px;
  width: 357px;
  height: 63px;
  background-color: #a4f492;
}

.event-page .text-wrapper-2 {
  position: absolute;
  top: 174px;
  left: 44px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.event-page .rectangle-2 {
  position: absolute;
  top: 310px;
  left: 22px;
  width: 357px;
  height: 297px;
  background-color: #fff82d;
}

.event-page .player-team {
  position: absolute;
  top: 331px;
  left: 44px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .text-wrapper-3 {
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
}

.event-page .text-wrapper-4 {
  font-family: "Inter-Italic", Helvetica;
  font-style: italic;
}
```
## OUTPUT:

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
