# Ex09 Event Registration Web Application
# Date:3.12.2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:

##index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="registration" ><div class="registration-card" ><div class="introduction" ><div class="eyebrow" >YOU’RE INVITED</div>
<div class="title" >Event registration</div>
<p class="description" >Complete the details below to register for your event.</p></div>
<div class="divider" ></div>
<div class="div" ><div class="div-2" ><div class="section-title" >Personal details</div>
<p class="section-description" >Tell us a little about yourself.</p></div>
<div class="div-3" ><div class="div-4" ><label class="label" for="input-1">First name *</label>
<input class="input" placeholder="Enter your first name" type="text" id="input-1" /></div>
<div class="div-4" ><label class="label" for="input-2">Last name *</label>
<input class="input" placeholder="Enter your last name" type="text" id="input-2" /></div></div>
<div class="div-3" ><div class="div-4" ><label class="label" for="input-3">Email address *</label>
<input class="input" placeholder="you@example.com" type="email" id="input-3" /></div>
<div class="div-4" ><label class="label" for="input-4">Phone number</label>
<input class="input" placeholder="Enter your phone number" type="tel" id="input-4" /></div></div></div>
<div class="divider" ></div>
<div class="div" ><div class="div-2" ><div class="section-title" >Event details</div>
<p class="section-description" >Let us know what you’re registering for.</p></div>
<div class="div-3" ><div class="div-4" ><div class="label" >Event *</div>
<div class="input-2" ><div class="placeholder" >Select an event</div>
<div class="dropdown-indicator" >⌄</div></div></div>
<div class="div-4" ><div class="label" >Number of attendees *</div>
<div class="input-2" ><div class="placeholder" >Select number</div>
<div class="dropdown-indicator" >⌄</div></div></div></div></div>
<div class="submit-section" ><div class="register-button" ><div class="button-label" >Complete registration</div></div>
<div class="required-fields-note" >* Required fields</div></div></div></div>
</body>
</html>

##global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}

##style.css

.registration {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 50px 0px 40px;
  position: relative;
}

.registration .registration-card {
  display: flex;
  flex-direction: column;
  width: 680px;
  align-items: flex-start;
  gap: 28px;
  padding: 42px 48px;
  position: relative;
  flex: 0 0 auto;
  background-color: #ffffff;
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid;
  border-color: #dce3dc;
}

.registration .introduction {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 10px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.registration .eyebrow {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #2e6147;
  font-size: 11px;
  letter-spacing: 1.4px;
  line-height: normal;
  white-space: nowrap;
}

.registration .title {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #202b26;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .description {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #68756c;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .divider {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 1px;
  background-color: #dce3dc;
}

.registration .div {
  flex-direction: column;
  gap: 18px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.registration .div-2 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 5px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.registration .section-title {
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #202b26;
  font-size: 17px;
  position: relative;
  width: fit-content;
  letter-spacing: 0;
  line-height: normal;
}

.registration .section-description {
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #68756c;
  font-size: 13px;
  position: relative;
  width: fit-content;
  letter-spacing: 0;
  line-height: normal;
}

.registration .div-3 {
  gap: 16px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.registration .div-4 {
  flex-direction: column;
  gap: 8px;
  flex: 1;
  flex-grow: 1;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.registration .label {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #202b26;
  font-size: 13px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .input {
  height: 48px;
  padding: 0px 14px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #dce3dc;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #98a39b;
  font-size: 14px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .input-2 {
  justify-content: space-between;
  display: flex;
  height: 48px;
  align-items: center;
  padding: 0px 14px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #dce3dc;
}

.registration .placeholder {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #98a39b;
  font-size: 14px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .dropdown-indicator {
  position: relative;
  width: fit-content;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #68756c;
  font-size: 18px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .submit-section {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 14px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.registration .register-button {
  display: flex;
  height: 52px;
  align-items: center;
  justify-content: center;
  gap: 8px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #2e6147;
  border-radius: 8px;
  overflow: hidden;
}

.registration .button-label {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.registration .required-fields-note {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #68756c;
  font-size: 12px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

# OUTPUT:

<img width="890" height="728" alt="Screenshot 2026-12-14 224727" src="https://github.com/user-attachments/assets/1c172b53-0055-4267-bdd9-2d97274b08ae" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
