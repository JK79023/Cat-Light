# Cat Light

A simple interactive web application that simulates a light switch using a bulb and a cat illustration. Users can turn the light ON or OFF using the control buttons, which dynamically changes the bulb image, cat appearance, switch status, and button styling.

## 🌐 Live Demo

[View Live Website](https://catlight7.ccbp.tech)

## ✨ Features

* Interactive ON and OFF light controls
* Dynamically changes the bulb between ON and OFF states
* Changes the cat image based on the light state
* Displays the current switch status as "Switched On" or "Switched Off"
* Dynamically updates the button colors according to the selected state
* Clean and simple dark-themed interface
* Responsive layout using Bootstrap utility classes

## ⚙️ How It Works

The application starts with the bulb switched ON and the cat displayed with open eyes.

When the **OFF** button is clicked:

* The bulb changes to the OFF image.
* The cat changes to the image with visible eyes.
* The status changes to **"Switched Off"**.
* The switch button colors are updated to indicate the current state.

When the **ON** button is clicked:

* The bulb changes back to the ON image.
* The cat returns to its normal image.
* The status changes to **"Switched On"**.
* The switch button colors are restored to indicate the ON state.

JavaScript functions `switchOn()` and `switchOff()` handle these dynamic changes by modifying the image sources, text content, and button styles through DOM manipulation.

## 🛠️ Technologies Used

* **HTML5** – Used to structure the application and its components.
* **CSS3** – Used for custom styling, colors, sizing, spacing, typography, and layout.
* **JavaScript** – Used to implement the interactive ON/OFF functionality and manipulate DOM elements dynamically.
* **Bootstrap 4.5.2** – Used for responsive layout and utility classes such as flexbox, text alignment, and spacing.
* **Google Fonts** – Used for typography and visual styling.

## 📂 Project Structure

```text
Cat-Light/
│
├── index.html
├── style.css
└── script.js
```

## 📌 Project Highlights

* Built an interactive light-switch simulation using JavaScript DOM manipulation.
* Implemented dynamic image and text updates based on user actions.
* Used JavaScript to modify CSS properties dynamically according to the selected switch state.
* Used Bootstrap utilities to create a structured and responsive layout.
* Designed a simple dark-themed interface with a switch control panel.

## 🚀 Deployment

The project is deployed and available online at:

**https://catlight7.ccbp.tech**

## 👨‍💻 Technologies

`HTML5` `CSS3` `JavaScript` `Bootstrap 4.5.2`

## 📄 License

This project is created for educational and portfolio purposes.
