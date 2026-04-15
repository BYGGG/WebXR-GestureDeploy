# Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Usage](#usage)

## Overview
This repository provides an online inference WebXR backend for [GestureTrainer](https://github.com/BYGGG/GestureTrainer). It can be deployed on a web server to visualize and infer gestures in real-time using a Mixed Reality (MR) headset.

## Features
- **Accessible:** Easily accessed via the headset's built-in browser over HTTPS.  
- **Online Inference:** Real-time gesture recognition through WebXR.

## Prerequisites
- A web server with Nginx (e.g., Ubuntu VPS)
- A domain with SSL/HTTPS configured (e.g., via [Let's Encrypt](https://letsencrypt.org/))
- Node.js (for installing dependencies)
- A WebXR-enabled headset (e.g., Meta Quest 3)

## Usage

1. **Clone and Install**  
   - SSH into your server and clone this repository into your web directory:
```bash
     cd /var/www/your-site
     git clone https://github.com/BYGGG/WebXR-GestureDeploy.git WebDeploy
     cd WebDeploy
     npm install
```

2. **Configure Nginx**  
   - WebXR hand tracking requires HTTPS, so your domain must have SSL configured.
   - Add a location block to your Nginx site config to serve the project:
```nginx
     location = /WebDeploy {
         return 301 /WebDeploy/;
     }

     location /WebDeploy/ {
         alias /var/www/your-site/WebDeploy/;
         try_files $uri $uri/ =404;
     }
```
   - Test and reload Nginx:
```bash
     sudo nginx -t
     sudo systemctl reload nginx
```

3. **Setup Before Inference**  
   - In `onnxInference.js`, define the following based on your dataset:
     - **Window size**  
     - **Step size**  
     - **Model directory**  
     - **Mean and standard deviation** values  
   - In `xrInput.js`, define the **gesture class names** corresponding to your dataset so the correct gesture class will be displayed during inference.

4. **Access from Your Headset**  
   - On your headset's browser, navigate to your deployment URL (e.g., `https://your-domain.com/WebDeploy/`).
   - You should see a button labeled **Enter VR** at the bottom of the scene. Enter VR mode to begin online gesture inference.  
   - A successful run should look like this:  
     
   ![image](https://github.com/user-attachments/assets/d831d744-5ff8-41c3-bce3-2036185e336b)

### Reference
This project builds upon work from [threejs-webxr-hands-example](https://github.com/vrmeup/threejs-webxr-hands-example) to create the virtual scene. Many thanks to the contributors of that project!
