2. Configure `URL` (required):

    1. Go to your Nextcloud website
    2. Go to the "files" menu at the top
    3. Now in the lower left corner, select "Settings"
    4. Copy the whole WebDAV URL you see there
    5. And place it after the `URL=`
![WebDAVURL](https://github.com/thijstakken/MusicService/assets/23289714/58bf9522-efc1-46be-8585-ff04b5dae44c)

<br>
<br>
<br>
<br>


3. Configure `DIRECTORY` (required): <br/>

    - Option 1: You can leave it empty like this `-e DIRECTORY= \`, then it will save the files to the root directory off your cloud storage. (not recommended) 
    
    <br>

    - Option 2: Or you can specify a custom directory, like your music folder:<br>
    1. Navigate to your music folder in Nextcloud 
    2. In the URL you have to copy the path, everything between `dir=` and the `&fileid=2274`
    3. And then copy it to the DIRECTORY variable, example: `/some/01%20my%20music`
![DirectoryLocationVariantBackup](https://github.com/thijstakken/MusicService/assets/23289714/13dab60c-475b-423c-a9cc-fc9fc54621ae)

<br>
<br>


4. Configure `USERNAME` (required): <br>
    1. Go to your Nextcloud webpage and and click on your user-icon in the top right
    2. Click "View profile"
    3. Copy and paste your username in the USERNAME variable

![ncusername](https://github.com/thijstakken/MusicService/assets/23289714/769e9fc0-8364-4efd-8ab2-ce6650189965)
    
<br>
<br>

5. Configure `PASSWORD` (required): <br/>

    - Option 1: (account without 2FA multifactor)
    1. Copy your password into the PASSWORD variable
    
    <br>
    
![ncusername](https://github.com/thijstakken/MusicService/assets/23289714/769e9fc0-8364-4efd-8ab2-ce6650189965)
    
<br>

    - Option 2: (account has 2FA multifactor protection)
    1. Go to the right top corner of your Nextcloud website and click the user-icon 
    2. Click on `Settings`

<br>


![securityNavigation](https://github.com/thijstakken/MusicService/assets/23289714/4971a33c-6075-4581-bf15-0c6bc7258024)

<br>

    3. In the left bar, go to "Security" 

<br>

    4. Scroll down to the bottom where you will find `Devices & sessions`

![generateAppPassword](https://github.com/thijstakken/MusicService/assets/23289714/6870c56e-4446-4de4-8a96-73d55d08d264)



    5. Fill in an app name like `musicservice`
    6. Click `Create new app password`
    7. Copy the code that appears (53Xqg-...) into the PASSWORD variable

![CredentialGenerated](https://github.com/thijstakken/MusicService/assets/23289714/83ac8e6a-8f34-456d-a117-8686a5d9af39)