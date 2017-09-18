This login method uses cookie hijacking to access the Splatnet 2 API.  These cookies expire within a few days and you will need repeat this method when it does.

Warning: This method is potentially unsafe and can access all information that passes through your device.  It is recommended that you use an android emulator to capture the cookie.

Since this method is unsafe I recommend that you or a friend review the relevant source code [here](https://github.com/hymm/squid-tracks/blob/mitm-get-cookie/public/main/mitm-read-cookie.js) to confirm that nothing malicious is going on.

As a further method of protecting yourself, or if you don't have a phone, I would recommend installing an android emulator like [NOX](https://www.bignox.com/) and running the Switch App from there.

Instructions
1. Connect Computer and Phone to same network.
2. Start SquidTracks
3. Click "Login with Cookie"
1. Click on the Start Proxy button.
2. Change settings on phone to proxy though ip address and port listed on button. 
    * [Android Instructions](https://github.com/hymm/squid-tracks/wiki/Setting-the-Proxy-for-Android-%5Ben%5D)   
    * IOS Instructions link
3. Disable Mobile Data to force phone to go through proxy.
3. use a web browser to goto **http://squidtracks.ink**.  Click download and install the certificate.  Name the certificate **SquidTracks**.  
    * On Android, this should automatically pop up the install certificate dialog.  Name the certificate **SquidTracks**
    * IOS Instructions Link.
4. Open splatnet on the official app.  SquidTracks should automatically log you in.
5. remove proxy and cert.  
    * Android Instructions.  
    * IOS Instructions