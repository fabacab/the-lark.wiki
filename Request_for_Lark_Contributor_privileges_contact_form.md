> [[Home|Wiki]] ▸ [[WordPress]] ▸ [[Plugins]] ▸ [[Contact Form 7]] ▸ **Request for Lark Contributor privileges contact form**

This contact form is used to trigger an email notification to a Lark Editor that a given user account would like permission to submit work through the website submissions system.

====== Main ======

* **Title**: `Request for Lark Contributor privileges`

====== Form ======

```
[hidden your-email default:user_email]
[submit "Request Lark Contributor Status"]
```

====== Mail ======

Replace `DOMAIN_NAME.XYZ` in the settings below with the domain name of the website.

* **To**: (choose an email address)
* **From**: `"Lark Contributor Submission System" <wordpress@DOMAIN_NAME.XYZ>`
* **Subject**: `The Lark: "[your-email] requests Lark Contributor privileges"`
* **Message Body**: `[your-email] wants to submit artwork to The Lark and has requested Lark Contributor privileges.`

====== Messages ======

* **Sender's message was sent successfully**: `Thank you for requesting Lark Contributor privileges. We have received your request and will promote your privileges as soon as we review your account details.`

====== Additional Settings ======

```
subscribers_only: true
```
