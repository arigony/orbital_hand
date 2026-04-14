# Orbitals in the Hand

An interactive web application for augmented-reality visualization of atomic orbitals using camera-based hand tracking. The project was designed for educational use, allowing students and instructors to explore different orbitals directly above the palm of the hand in a visual and intuitive way.

## Overview

The system uses the device camera to detect a hand in real time and place a 3D representation of atomic orbitals over it. Rendering happens directly in the browser, with no app installation required.

Users can switch between different orbital types, adjust scale and point density, enable automatic rotation, and toggle between the front and rear cameras.

## Features

- Real-time 3D visualization of atomic orbitals above the hand
- Support for the following orbitals:
  - `1s`
  - `2s`
  - `2pₓ`, `2pᵧ`, `2p_z`
  - `3d_z²`, `3d_x²−y²`, `3d_xy`, `3d_xz`, `3d_yz`
  - `4f_z³`, `4f_xz²`, `4f_yz²`, `4f_xyz`, `4f_z(x²−y²)`, `4f_x(x²−3y²)`, `4f_y(3x²−y²)`
- Orbital scale control
- Point-density control
- Automatic model rotation
- Front/rear camera switching
- Interface adapted for mobile and desktop use
- Fully browser-based execution

## Technologies Used

- HTML5
- CSS3
- JavaScript
- [Three.js](https://threejs.org/) for 3D rendering
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) for hand detection

## How to Use

1. Open `index.html` in a compatible browser.
2. Allow camera access.
3. Click **Start Camera**.
4. Position an open hand in front of the camera.
5. Select the desired orbital.
6. Adjust scale, point density, and rotation as needed.

## Requirements

For best performance, the following are recommended:

- A modern browser with WebGL support
- Camera access permission
- Good lighting conditions
- HTTPS hosting or a local server environment

## Project Structure

```bash
.
├── index.html
└── README.md
```
