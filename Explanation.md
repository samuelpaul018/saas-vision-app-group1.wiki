# Explanation

## Project Overview
This project is a Software as a Service web application built with Node.js and Express. It allows users to upload an image through a browser form. The server processes the uploaded image and sends it to the Google Cloud Vision API for label detection. The detected labels are then displayed back to the user in a formatted HTML results page.

## How the code works

### Client Side
The client side is a simple HTML form rendered with EJS. The form uses `multipart/form-data` encoding so that image files can be uploaded from the browser to the server.

### Server Side
The server is built using Node.js and Express. It accepts image uploads, reads the image data, and uses the Google Cloud Vision client library to send the image to the Vision Label Detection service.

### Google Cloud Vision API
The uploaded image is analyzed using the Google Cloud Vision API. The API returns label annotations that describe the contents of the image. For each label, the app displays:
- label name
- confidence score
- topicality score

### Result Rendering
The server passes the Vision API response data into an EJS template that generates a clean HTML results page for the browser.

## Deployment to Google App Engine
The application was deployed to Google App Engine using the `app.yaml` configuration file and the `gcloud app deploy` command. After deployment, the application became publicly accessible through the App Engine URL.

## Technologies Used
- Node.js
- Express
- EJS
- Multer
- Google Cloud Vision API
- Google App Engine
- GitHub