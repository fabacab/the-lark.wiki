> [[Home|Wiki]] ▸ [[WordPress]] ▸ [[WordPress Core]] ▸ **Roles**

WordPress User Roles are a way of grouping [[Users]] into like and unlike sets. The role or roles a user is associated with determines that user's capabilities in the system. Typically, roles with more access privileges enable all the user capabilities that a less privileged role does, and then some.

The roles we use map almost directly to the features of [[WordPress Core]]. The exception is the `contributor` role, which by default will not allow contributors to submit upload files (such as images or PDFs) of their submissions. We therefor create a custom `lark_contributor` role that is a duplicate of the stock `contributor` role and explicitly grant it the `upload_files` capability.

Each role is described in detail on its own wiki page:

* [[Administrator role|Administrator]]
* [[Editor role|Editor]]
* [[Lark Contributor role|Lark Contributor]]
* [[Subscriber role|Subscriber]]

For more information, see [[https://codex.wordpress.org/Roles_and_Capabilities|the "Roles and capabilities" page on the WordPress Codex]].
