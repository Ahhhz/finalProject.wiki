High Level Game Plan:

1. Pick an OCR Service. 
 * This one looks great: [Google](https://console.cloud.google.com/freetrial?_ga=1.55743213.757974379.1496602478&pli=1&page=0) | [Docs](https://cloud.google.com/vision/)
 * Also check this out: [Quora](https://www.quora.com/What-are-some-well-known-OCR-APIs-available-as-a-Webservice)
 * Either way, make sure you can get the relative positions of the text
2. Mobile web-page (not app - just HTML page with css) that will allow user to upload a photo from camera and push it out to the vision service
3. If your OCR Service doesnt work via frontend, consider AWS or [WebTask](https://webtask.io/)
4. Overlay the response with the photo - done.
5. Add a simple word search (http://fusejs.io/)