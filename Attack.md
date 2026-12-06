Here's a walkthrough for username enumeration against a login portal using Burp Suite.

_Make sure download the VPN config and connected to VPN_

## 1. Set up your proxy

- Open Burp Suite → go to **Proxy - Proxy Settings** and confirm Burp is listening on `127.0.0.1:8080`.
- Copy & Paste the provided IP to BUrp's browser

![Screenshot: Burp proxy listener settings](burp-proxy-listener-settings.png)

## 2. Capture a baseline login request

- With intercept on, navigate to the login portal and submit a login attempt with a **known-invalid username** and any password.
- In Burp, find this request in **Proxy -> HTTP history** and send it to **Intruder** (Ctrl+I / right-click -> Send to Intruder).

![Screenshot: HTTP history with the captured login POST request](http-history-with-capture-login-POST-request.png)

## 3. Configure Intruder

- In the Intruder tab, go to **Positions**. Click the username parameter value and mark it by -> Clicking "Add `§` button
- Set attack type to **Sniper**.
- Go to **Payloads**, set payload type to **Simple list**, and load provided usernames file (paste or "Load" the file).

![Screenshot: Intruder Payloads tab with the usernames list loaded](intruder-payloads-with-usernames.png)


## 4. Run the attack and review results

- Click **Start attack**.
- Sort the results table by **Length**, **Status**, or the Grep-Match columns you configured. A valid username usually stands out as a length/status outlier compared to the rest.

![Screenshot: Intruder results grid, sorted by length, with the outlier row visible](monitor-intruder.png)
