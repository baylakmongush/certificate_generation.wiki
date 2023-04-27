## Welcome to the certificate_generation wiki!

### Creating a project in GCP (Google Cloud Platform) involves a few steps. Here's a step-by-step guide to creating a project in GCP:

1. Go to the GCP Console at `https://console.cloud.google.com/` and sign in.
2. Click the "Select a project" drop-down menu at the top of the page and click "New Project".
3. Give your project a name and click "Create".
4. After your project is created, select it from the "Select a project" drop-down menu at the top of the page.
5. Go to the API Library from the left-hand menu and search for the `Google Drive API` and `Google Sheets API`.
6. Enable both APIs by clicking on the "Enable" button.
7. Click on the "Credentials" option in the left-hand menu.
8. Click on the "Create credentials" button and select "Service account key".
9. Give your service account a name and a role (for example, Project > Editor) and click "Create".
10. A JSON file will be downloaded to your computer. This file contains the private key for your service account.
11. Go to Google Sheets and open the sheet you want to access with your service account.
12. Click on the "Share" button in the top right-hand corner of the page.
13. Share the sheet with the email address of the service account you just created.
14. Move the downloaded JSON file to your project folder and rename it to "service_account.json".
15. Create a new folder named "~/.config/gspread" in your home directory.
16. Move the "service_account.json" file into the "~/.config/gspread" folder.
17. Go back to the API Console and select "OAuth consent screen" from the left-hand menu.
18. Choose "External" and enter your application name.
19. Click "Save".
20. Select "Credentials" from the left-hand menu and click on "Create credentials".
21. Select "OAuth client ID".
22. Select "Web application".
23. Enter a name for your OAuth client ID.
24. Enter "http://localhost:8080/" in both the "Authorized JavaScript origins" and "Authorized redirect URIs" fields.
25. Click "Create".
26. Download the JSON file for your OAuth client ID and rename it to "client_secret.json".
27. Move the "client_secret.json" file to the "~/.config/gdrive/" folder.



>Now you can connect to Google Drive and Google Sheets using Python. To do this, you can use the gspread and google-auth modules. Here's an example:


```
import gspread
from google.oauth2.service_account import Credentials

# Create a credentials object from the service account JSON file
creds = Credentials.from_service_account_file('~/config/gspread/service_account.json')

# Connect to the Google Sheets API
client = gspread.authorize(creds)

# Open a sheet by name
sheet = client.open('Sheet1').sheet1

# Read cell A1
value = sheet.cell(1, 1).value

# Write to cell A1
sheet.update_cell(1, 1, 'Hello, world!')

```
