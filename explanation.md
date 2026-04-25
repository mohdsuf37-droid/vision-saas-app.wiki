# Code Explanation

## How It Works

### Client Side (public/index.html)
An HTML form allows the user to select an image file from 
their browser. The form uses enctype="multipart/form-data" 
and POST method to send the image to the server at /upload.

### Server Side (app.js)
- Express serves the static HTML form
- Multer middleware receives the uploaded image and stores 
  it in memory (no disk storage needed)
- The image buffer is sent directly to Google Cloud Vision 
  API using the @google-cloud/vision client library
- Vision API returns label annotations with confidence scores
- The server builds and returns a formatted HTML page 
  showing all detected labels and their scores

### Deployment to Google App Engine
1. Created a Google Cloud project
2. Enabled Vision API and App Engine
3. Added app.yaml with runtime: nodejs20
4. Ran: gcloud app deploy
5. App is live at https://vision-saas-app.uc.r.appspot.com