# Quick Guide
Currently our application requires ARM Translation as the headset library requires ARM.
However, for developers that do not have an android phone or would like to work on a virtual environment, the standard free version of Genymotion does not have those capabilities. Thus this guide will help developers tweak their Genymotion environment to be able to handle our application.
  
## Step 1: Download/Setup Genymotion
- If you have not done so already, download Genymotion via their [website](https://www.genymotion.com/thank-you-freemium/).
- Next download a virtual phone with an API suitable for the application (API 18 - 23, but to be honest 21 or 22 would be best for testing).

## Step 2: Setup Genymotion with ARM Translator 
- Go download the [ARM Translator](http://www.mirrorcreator.com/files/0ZIO8PME/Genymotion-ARM-Translation_v1.1.zip_links)) and keep it in zip format.
- Next open up your virtual phone you created with Genymotion.
- Drag the translator zip onto the virtual phone screen.
- A popup will show up and tell you that 'file transfer' is occurring.
- Another popup might come up and ask if you want to flash it, just say yes.
- Once download is complete, restart the virtual phone.
- Once restarted, download and run the application on the virtual phone and it will run.

## Step 3: Optional(?) GApps Download
Not sure if this is necessary since I have been able to test our application without it, and downloading it gives me a popup telling me it didn't install correctly every time I try to use our app...
But if you insist that you want this, try to track down the correct GApps zip file for your virtual phone's API.
This [page](https://gist.github.com/wbroek/9321145) will go over this (and the ARM stuff too lol).# 
