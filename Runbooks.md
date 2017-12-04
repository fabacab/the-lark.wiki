> [[Home|Wiki]] ▸ **Runbooks**

A [[https://en.wikipedia.org/wiki/Runbook|runbook]] is a set of documents describing the standard operating procedure(s) (SOPs) for accomplishing one or more specific tasks. It is not "documentation" as much as it is "instructions for humans." These are listed in (roughly) dependent order; the procedure at the top must be accomplished before the procedure at the end can be attempted.

> :warning: 🔰 These procedures and the runbooks themselves are specific to [[The Lark]] and elide mentions of options whose defaults are desirable. **Always double-check that the runbook is up to date before using it** and that default options from your service provider have not changed in undesirable ways.

===== Contents =====

> 📝 Since there aren't (too) many of these yet, these procedures are all written on one page. If these instructions expand, the procedures should be moved to their own pages associated with this Runbooks page.

1. [Register domain name](#runbooks_register-domain-name)
2. [Rent Web server hosting space](#runbooks_rent-web-server-hosting-space)
3. [Create a new fully-hosted domain](#runbooks_create-a-new-fully-hosted-domain)
	1. [Activate Let's Encrypt](#runbooks_create-a-new-fully-hosted-domain_activate-let-s-encrypt)
4. [Install WordPress](#runbooks_install-wordpress)
	1. [Configure WordPress](#runbooks_install-wordpress_configure-wordpress)
5. [Backup website](#runbooks_backup-website)
6. [Restore website](#runbooks_restore-website)

===== Register domain name =====

1. Log into the [[https://panel.dreamhost.com/|DreamHost Panel]].
2. Expand the *Domains* menu.
3. Click on the *Registrations* submenu item.
4. In the *Register a New Domain* text box, enter the domain name you would like to register.
5. Press the *Search* button.
6. Press the *Buy now* button next to the domain name you would like to register.

===== Rent Web server hosting space =====

> 🚧 TK-TODO

===== Create a new fully-hosted domain =====

1. Log in to the [[https://panel.dreamhost.com/|DreamHost Panel]].
2. Expand the *Domains* menu.
3. Click on the *Manage domains* submenu item.
4. Press the //Add Hosting to a Domain/Sub-Domain// button.
5. Under the *Fully Hosted* section, enter the following information:
	1. Domain to host: `DOMAIN_NAME.XYZ` (such as `example.com` or `test.example.com`
	2. Remove WWW
	3. HTTPS: *enabled* (checked) - This [activates Let's Encrypt](#runbooks_create-a-new-fully-hosted-domain_activate-let-s-encrypt) during site creation, but this can also be done later.
6. Click the *Fully host this domain* button.

==== Activate Let's Encrypt ====

[[https://letsencrypt.org/|Let's Encrypt]] is a recognized [[https://en.wikipedia.org/wiki/Transport_Layer_Security|Transport Layer Security]] (TLS) [[https://en.wikipedia.org/wiki/Certificate_authority|Certificate Authority]] (CA) that provides digital certificates free of charge. These certificates provide, in cryptographic terms, the most basic assertion of the Web server's identity. Using TLS is required to have the "green padlock icon" in the address bar of the Web browser's interface.

**Do this** to activate Let's Encrypt for a domain:

1. Log in to the [[https://panel.dreamhost.com/|DreamHost Panel]].
2. Expand the *Domains* menu.
3. Click on *Secure hosting*
4. Under the *Add a new SSL certificate* heading, click on "Let's Encrypt SSL"
5. Choose a domain: (the domain to add Let's Encrypt to)
6. I agree to the Let's Encrypt terms of service: *enabled* (checked)
7. Click the *Add Now* button.

===== Install WordPress =====

1. Log in to the [[https://panel.dreamhost.com/|DreamHost Panel]].
2. Expand the *Goodies* menu.
3. Click on //One-Click Installs//
4. Click on *WordPress*, then set:
	1. Install to: *DOMAIN_NAME*
	2. Select database: "Automatically Create Database"
	3. Deluxe install: *disabled* (unchecked)
5. Click "Install it for me now!"

==== Configure WordPress ====

This section provides a standard operating procedure for the documentation in [[WordPress Core settings]] and related pages (such as [[Plugins]]).

1. Log in to your WordPress account as a user with administrative privileges.
2. Check for and install any available updates:
	1. From the *Dashboard* menu, select *Updates* in the submenu.
	2. Perform any updates offered.
3. Configure [[WordPress Core settings]]:
	1. From the *Dashboard* menu on the left, select *Settings* and then *General*:
		1. Site Title: (choose a title) :)
		2. Tagline: (choose a tagline, or leave it blank)
		3. Email: (choose an appropriate address)
		4. Membership ("Anyone can register"): enabled (checked)
		5. Timezone: (choose an appropriate timezone)
		6. Press the *Save Changes* button.
	2. From the *Dashboard* menu on the left, select *Settings* and then *Discussion*:
		1. Allow people to post comments on new articles: *disabled* (unchecked)
		2. Users must be registered and logged in to comment: *enabled* (checked)
		3. Comment author must have a previously approved comment: *enabled* (checked)
		4. Press the *Save Changes* button.
4. Define default [[Posts]] (timed content):
	1. From the *Dashboard* menu on the left, select *Posts*, then *All Posts*:
		1. Edit, or optionally delete, the default "Sample Post" (you can create new posts later, if you wish).
5. Define default [[Pages]] (static content):
	1. From the *Dashboard* menu on the left, select *Pages*, then *All Pages*:
		1. Edit the default "Sample Page" to be the [[Home page]] content.
		2. Delete the default sample comment also on the page. (You can do this from the "Comments" meta box, or by going to the *Dashboard* menu on the left, selecting *Comments*, then clicking the *Trash* link underneath the comment you want to delete.)
6. Delete any pre-installed but unwanted [[Plugins]], if any have been automatically installed:
	1. From the *Dashboard* menu on the left, select *Plugins*, then *Installed Plugins*.
		1. Deactivate any active and unwanted plugins by clicking on the *Deactivate* link underneath each displayed plugin item.
		2. Once deactivated, click *Delete* on the deactivated plugin to remove it from the system.
7. Install [[Plugins]]:
	1. From the *Dashboard* menu on the left, select *Plugins*, then *Add New*:
		1. Search for `User Role Editor`; install and activate it.
		2. Search for `Contact Form 7`; install and activate it.
		3. Search for `WP-SpamShield`; install and activate it.
8. Add non-administrative user(s):
	1. From the *Dashboard* menu on the left, select *Users*, then *Add New*:
		1. Username: (choose a username, such as your name)
		2. Email: (set an email address, such as your email address)
		3. Send User Notification: *disabled* (unchecked)
		4. Role: *Editor* (`editor`) - This role provides editorial access to the site content but does not allow access to any [[WordPress Core settings]], [[Plugins]], [[Themes]], or [[Users]] administration.
		5. Press the *Add New User* button.
		6. Repeat this section for each desired Editor you want to add.
9. Add [[Contact Form 7]] contact forms:
	1. From the *Dashboard* menu on the left, select *Contact*, then *Add New*:
		1. Create the "Request for Lark Contributor privileges" contact form:
			1. Title: `Request for Lark Contributor privileges`
			2. In the *Form* tab, enter the following text: `[hidden your-email default:user_email][submit "Request Lark Contributor Status"]`
			3. In the *Mail* tab:
				1. To: (choose an email address to send requests to)
				2. From: `"Lark Contributor Submission System" <wordpress@DOMAIN_NAME.XYZ>`
				3. Subject: `The Lark: "[your-email] requests Lark Contributor privileges"`
				4. Message Body: `[your-email] wants to submit artwork to The Lark and has requested Lark Contributor privileges.`
			4. In the *Messages* tab:
				1. Sender's message was sent successfully: `Thank you for requesting Lark Contributor privileges. We have received your request and will promote your privileges as soon as we review your account details.`
			5. In the *Additional Settings* tab:
				1. Text box: `subscribers_only: true`
			6. Press the *Save* button.
10. Compose initial website [[Pages]]:
	1. From the *Dashboard* menu on the left, select *Pages*, then *Add New*:
		1. See the [[Pages]] page for page details. Make sure you include at least:
			1. [[Contact page]]
			2. [[Submission Guidelines page]]
			3. [[Email submission guidelines page]]
			4. [[Website submission guidelines]]
			5. [[Copyright and Payment page]]
			6. [[Issues page]]
			7. [[Masthead page]]
			8. [[Support page]]
11. Add the [[Lark Contributor role]]:
	1. From the *Dashboard* menu on the left, select *Users*, then *User Role Editor*.
	2. Press the *Add Role* button to open the "Add New Role" dialogue window:
		1. Role name (ID): `lark_contributor`
		2. Display Role Name: `Lark Contributor`
		3. Make copy of: *Contributor* (`contributor`)
		4. Press the *Add Role* button.
	3. With the new role selected in the *Select Role and change its capabilites* dropdown menu, edit the capabilities of the role:
		1. `upload_files`: *enabled* (checked)
12. Install and activate the desired WordPress Theme. (The default theme, [[Twenty Seventeen]], is fine for now.)
13. Delete any pre-installed but unwanted [[Themes]], if any have been automatically installed:
	1. From the *Dashboard* menu on the left, select *Appearance*, then *Themes*.
	2. Click on any inactive Theme to view its details screen.
	3. Click on the *Delete* link to remove it from the system.
14. Configure the [[Twenty Seventeen]] theme using the WordPress Customizer.
	1. From the *Dashboard* menu on the left, select *Appearance*, then *Themes*.
	2. Click on the active theme to view its details screen.
	3. Press the *Customize* button to launch the Customizer for this theme.
	4. See the [[Twenty Seventeen]] page for documented settings.

===== Backup website =====

This standard operating procedure describes the process of creating a full backup of a live system. These steps should be performed periodically (weekly?) and the data it produces should be secured and kept available in case of disaster.

1. Log in to the [[https://panel.dreamhost.com/|DreamHost Panel]].
2. Backup the website filesystem:
	1. Use a Secure File Transfer Protocol (SFTP) client such as the graphical [[https://en.wikipedia.org/wiki/FileZilla|FileZilla]] tool or [the `sftp(1)` command line utility](https://linux.die.net/man/1/sftp). (Read [[https://www.digitalocean.com/community/tutorials/how-to-use-sftp-to-securely-transfer-files-with-a-remote-server|a guide on SFTP]].) One possible set of commands that would work is the following, if you replace the `OS_USER` and `DOMAIN_NAME.XYZ` variables with the correct values:
	```sh
	mkdir -p ~/Documents/Work/"The Lark"/Backups # Create a sensible backups root location.
	cd !$                                               # Go there.
	mkdir $(date '+%Y-%m-%d')                           # Make a new folder for this specific backup.
	cd !$                                               # Go there.
	sftp OS_USER@DOMAIN_NAME.XYZ                        # Make an SFTP connection with the appropriate credentials.
	# At this point, your prompt will change to "sftp>" to indicate you are using the `sftp(1)` utility.
	# Enter your password when prompted.
	get -r DOMAIN_NAME.XYZ                              # Recursively download every file in the site's document root.
	quit                                                # Close the SFTP connection.
	```
3. Backup the website database:
	1. Expand the *Goodies* menu.
	2. Click on *MySQL Databases*
	3. Click the *phpMyAdmin* link associated with the line item corresponding to the database you want to back-up.
	4. Login to the phpMyAdmin interface using the database user's username and password. (You can retrieve this information on the "MySQL Databases" page from the DreamHost Panel.)
	5. Click on the name of the WordPress database in the phpMyAdmin left-hand navigation view.
	6. Click on the *Export* button at the top toolbar.
	7. Click on the *Go* button (with the default "Quick" options and "SQL" format).
	8. Save the file you are prompted to download in a safe, sensible place on your backup medium, such as an encrypted external hard drive or your encrypted laptop. Perhaps `~/Documents/Work/"The Lark"/Backups`, as with the filesystem backup.
	9. Press the *Logout* button to exit your phpMyAdmin session.

===== Restore website =====

This standard operating procedure describes restoring the website from a [backup](#runbooks_backup-website). Depending on the severity of the need to restore data, you may have to rebuild the entire system from scratch. This procedure links to other SOPs in the event that this is necessary.

> ⚠️ If the destination of the restore procedure is a different domain than the name from which the backup was created, there are additional steps that must be performed for a smooth transition. These are outside the scope of this SOP. To learn more about moving a WordPress site from one domain to another, see [[https://codex.wordpress.org/Moving_WordPress|the WordPress Codex's Moving WordPress page]].

1. If restoring the website to a new domain, complete the steps in the [Register domain name](#runbooks_register-domain-name) SOP.
2. If restoring the website to a new domain, complete the steps in the [Rent Web server hosting space](#runbooks_rent-web-server-hosting-space) SOP.
3. If restoring the website to a new hosting space, complete the steps in the [Create a new fully-hosted domain](#runbooks_create-a-new-fully-hosted-domain) SOP.
4. If restoring the website to a completely new WordPress instance, complete the steps in the [Install WordPress](#runbooks_install-wordpress) SOP.
5. Log in to the [[https://panel.dreamhost.com|DreamHost Panel]] if not already logged-in.
6. Restore the website database:
	1. Expand the *Goodies* menu.
	2. Click on *MySQL Databases*
	3. Click the *phpMyAdmin* link associated with the line item corresponding to the database you want to back-up.
	4. Login to the phpMyAdmin interface using the database user's username and password. (You can retrieve this information on the "MySQL Databases" page from the DreamHost Panel.)
	5. Click on the name of the WordPress database in the phpMyAdmin left-hand navigation view.
	6. Select (check the box next to) each of the tables in the database.
	7. In the *With selected:* drop-down menu, select *Drop*. **This will delete any existing WordPress application data.** phpMyAdmin will ask you to confirm this action to be doubly-sure this is what you meant to do.
	8. Click on the *Import* button at the top toolbar.
	9. Press the *Browse* button, select the `.sql` file downloaded from the backup procedure, and press the *Go* button.
7. Restore the website filesystem:
	1. Use a Secure File Transfer Protocol (SFTP) client such as the graphical [[https://en.wikipedia.org/wiki/FileZilla|FileZilla]] tool or [the `sftp(1)` command line utility](https://linux.die.net/man/1/sftp). (Read [[https://www.digitalocean.com/community/tutorials/how-to-use-sftp-to-securely-transfer-files-with-a-remote-server|a guide on SFTP]].) One possible set of commands that would work is the following, if you replace the `DATE`, `OS_USER`, and `DOMAIN_NAME.XYZ` variables with the correct values:
	```sh
	cd ~/Documents/Work/"The Lark"/Backups/DATE  # Go to a specific backup's folder.
	sftp OS_USER@DOMAIN_NAME.XYZ                        # Make an SFTP connection with the appropriate credentials.
	# At this point, your prompt will change to "sftp>" to indicate you are using the `sftp(1)` utility.
	# Enter your password when prompted.
	put -r DOMAIN_NAME.XYZ                              # Recursively upload every file to the site's document root.
	quit                                                # Close the SFTP connection.
	```
	2. Reconfigure WordPress's database access credentials, if they have changed. The access credentials will be different if you needed to re-create the database ("automatically") in a prior SOP.
	3. [Edit the `wp-config.php` file](https://codex.wordpress.org/Editing_wp-config.php) in the WordPress root folder with the appropriate database access credentials.
	4. Re-upload the `wp-config.php` file itself:
	```sh
	vim DOMAIN_NAME.XYZ/wp-config.php                               # Edit the configuration file.
	sftp OSUSER@DOMAIN_NAME.XYZ                                     # Make an SFTP connection.
	# At this point, your prompt will change to "sftp>" to indicate you are using the `sftp(1)` utility.
	# Enter your password when prompted.
	put DOMAIN_NAME.XYZ/wp-config.php DOMAIN_NAME.XYZ/wp-config.php # Upload the file.
	```
