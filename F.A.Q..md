# Frequently Asked Questions

## Avatar resizing
It's not a bug, it's a feature. Let's assume you have the EVE Portrait Size selected to Medium (128x128), it will resize all Avatar pictures to 128x128. This is to ensure unity. The EVE Portraits are downloaded in 256x256 format, then resize to whatever you size you have set; this is to allow easy switching between sizes without having to redownload all the Portraits.

However, this feature can be disabled, but it requires some manual work.

Open pre_edit/includes/functions_display.php in notepad (I suggest Notepad++ if you don't mind installing it)
Scroll to the bottom, where you should see the following 5 lines:

`if ($config['eveapi_validation'] && $config['eveapi_portrait'])`
`{`
`$avatar_width = $config['eveapi_portrait_size'];`
`$avatar_height = $config['eveapi_portrait_size'];`
`}`

Remove those 5 lines and save the file.
Upload the file and clear you forums cache.

## Minimum accessMask

For forum users;

* Public Information -> CharacterInfo = 8388608
* Public Information -> FacWarStats = 64
* Thus the minimum accessMask should be 8388672.


For forum user whose Character Standings will be pulled;

* Public Information -> CharacterInfo = 8388608
* Public Information -> FacWarStats = 64
* Communications -> ContactList = 16
* Thus the minimum accessMask should be 8388688.


A second key for forum user whose Corporation/Alliance Standings will be pulled;

* Communications -> ContactList = 16
* Key should be set for Corporation!
* Thus the minimum accessMask should be 16.

## TeamSpeak permissions

First you need to have an active forum account and be logged in.
Open up TeamSpeak, and connect to your TeamSpeak server.
Once connected, click on your own nickname, and copy the TeamSpeak UID you see on the right side of the screen (screenshot).
Keep TeamSpeak open while going to your forum in your webbrowser.
On the forum, go to User Control Panel -> Profile -> Account Settings (screenshot)
Paste the TeamSpeak UID in the TeamSpeak UID box, and click Submit.
Your TeamSpeak permissions should now have been automaticly given.


Let's assume you want to update your forum permissions and/or TeamSpeak permissions in the future when the forum administrator has changed some settings, then you will only need to;

Go to the forum and log in.
Go to User Control Panel -> Profile -> Account Settings (screenshot).
If all the information is still correct, there will be no need to change anything.
Click Submit, and the new permissions should automaticly be set.