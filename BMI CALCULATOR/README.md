# Advanced BMI Calculator

A modern, feature-rich Body Mass Index (BMI) calculator built with **HTML**, **JavaScript**, and **Tailwind CSS**.

## Features

- **🚀 Instant Calculation**: Get your BMI score immediately.
- **🎨 Glassmorphism Design**: Beautiful, modern UI with frosted glass effects.
- **🌙 Dark Mode**: Fully supported dark theme with persistent state (saved in local storage).
- **📊 Interactive Gauge**: Animated semi-circle gauge visualizes your position in the BMI scale.
- **🏃 Health Suggestions**: specific health tips based on your BMI category (Underweight, Normal, Overweight, Obese).
- **✨ Lottie Animations**: Dynamic animations that change according to your result.
- **📱 Mobile-First**: Fully responsive design that works great on all devices.

## Tech Stack

- **HTML5**: Semantic structure.
- **Tailwind CSS (CDN)**: Utility-first styling.
- **JavaScript (Vanilla)**: Logic for calculation, animations, and state management.
- **LottieFiles**: For lightweight, scalable vector animations.

## How to Run

1. **Clone or Download** the repository.
2. **Open `index.html`** in any modern web browser.
   - Or serve it locally using Python:
     ```bash
     python -m http.server 8000
     ```
3. **Enjoy!** No build step or installation required.

## Customization

The entire application is contained within a single file (`index.html`) for simplicity. You can easily modify the:
- **Color Palette**: via Tailwind classes.
- **BMI Thresholds**: in the `updateUI` function.
- **Health Tips**: in the `suggestions` object.

## License

Free to use for educational and personal projects.
