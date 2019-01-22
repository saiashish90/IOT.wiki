How to use Google Home

1. Create a Sinric.com account if you do not have one already

2. Go to [https://console.actions.google.com/](https://console.actions.google.com/)

3. Click Add

4. Name the project **Sinric**

5. Takes few seconds to create the project

6. Now you are on the home screen. Click **Home Control**

7. Click **Home Control**

8. Click **Name your Smart Home Action**

9. Name it **Sinric**. Click Save (upper right)

10. Click "Setup Account Linking"

11. Select **No**

12. Select **OAuth** and **Autherization Code**

13. Copy **Client ID** and **Client Secret** from Sinric website

14. Paste it accordingly and click next
Note: If you have not generated keys already, click Generate button to generate keys

Authorization URL: https://google.sinric.com/oauth

Token URL: https://google.sinric.com/token

15. Enter **user**. Click next

16. Enter **test**. Click Save

17. Select **Actions** under **Build** from left hand menu. Click **Add your first action**

18. Enter: https://sinric.com/api/v1/googlehome/event

Click Done.

19. Click Test

This will deploy and now you can start testing 

19. Open your **Google Home** mobile app. If you do not have it you must install it. Go to **Home Control** and click Add

20. Now you should see **Sinric** 

21. Click on **Sinric**. Use your sinric.com credentials to log in.

22. Click Login. Now you should be presented with link successful message.

**If you receive redirect error blah blah That's all we know.** Click Done. Login again then you will see success.

23. Here is how to connect and control example for ESP devices.
https://github.com/kakopappa/sinric/blob/master/arduino_examples/google_home_switch_example.ino

24. **Google Home Graph.**
Every time when you add a new device or remove an existing device in Sinric, Sinric must notify the Google about the change via "Request Sync" command. For Sinric to contact Google it requires an API key from Google. 

https://developers.google.com/actions/smarthome/create-app#agentUserId go to "Request Sync" section. Complete the steps mentioned there and update Sinric's Google HomeGraph API section that is available on the homepage.

**Without this when you add or remove a device you must sync in order to see the change you made in the Google Home app** to do that

1. You must unlink the account and relink the account. 
2. You can ask Google Home to sync eg: "hey, google sync my devices"
