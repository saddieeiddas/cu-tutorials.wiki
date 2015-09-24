This will describe the currently known REST API endpoints for Camelot Unchained and any useful information related to each.

## REST API Endpoints
### General Game-Wide Information
**Banners** - This endpoint includes all banners which are displayed by the patcher.
http://hatchery.camelotunchained.com:8000/api/banners  

Notes:
 * It appears that the patcher always uses 'hatchery' as the server for obtaining these banners.

### Server Specific Information

### Static Game Information

***
## Postman
The above endpoints are also saved to a Postman collection. To view these endpoints in Postman:
 1. ​Go to: https://www.getpostman.com
 2. Create an account, install the Chrome app, and log in.
 3. Within the Postman Chrome app, click the 'Import' button at the top.
 4. Select 'Download From Link' and enter: https://www.getpostman.com/collections/9be82cd77c3a079c9f7a

​You should now have a list of all the currently available REST API endpoints in the navigation bar on the left. If you select one, you'll see a brief description, the URL to the API, and you can click 'Send' to view the current content of that API.