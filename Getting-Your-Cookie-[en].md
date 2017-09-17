This login method uses cookie hijacking to access the Splatnet 2 API.  These cookies expire within a few days and you will need repeat this method when it does.

Warning: This method is potentially unsafe and can access all information that passes through your device.  It is recommended that you use an android emulator to capture the cookie.

Since this method is unsafe I recommend that you or a friend review the relevant source code [here](https://github.com/hymm/squid-tracks/blob/mitm-get-cookie/public/main/mitm-read-cookie.js) to confirm that nothing malicious is going on.

Instructions
1. Click on the Start Proxy button.
2. Change settings on phone to proxy though ip address.
3. download and install cert
4. go to splatnet on official app.  SquidTracks should automatically log you in.
5. remove proxy and cert