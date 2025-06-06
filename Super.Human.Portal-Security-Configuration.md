By default, Super.Human.Portal will only be accessible (with limited access) to Anonymous users.

If you want to allow authenticated users, you will need to add them to the ACL for SuperHumanPortal.nsf.   The minimum required access is:
- Access:  Depositor
- Read public documents

If you want to use the advanced features, you will need to add Administrator users:
1. Open Super.Human.Portal.nsf
2. Open the Configuration view
3. Open the `role_Administrator_users` document
4. Add the desired users to the list.  Options:
    - A specific user name:  "John Doe", "John Doe/ACME"
    - All users for an organization:  "*/ACME"
    - Multiple values are supported, separated with `,` or `;`
    - Groups are currently **not** supported.  This may be updated later.
5. Click Submit to save


IF you want to change which features are available to each level of authentication, you can update the `allow_roles_` configuration documents:

Value | Description
-- | --
All |  All users. Annonymous users require that allow_anonymous is set to "true"
Anonymous |  Unauthenticated users.  This requires that allow_anonymous is set to "true"
NotAnonymous | Authenticated users
Administrator | "Administrator" group described above

Entry | Default | Controlled Interface/Actions
-- | -- | --
allow_roles_additionalGenesis | Administrator | Genesis Apps/Additional.  Configure additional Genesis servers for managing applications
allow_roles_viewBookmarks | NotAnonymous | Bookmarks.   View and use the defined  custom bookmarks.
allow_roles_manageBookmarks | Administrator | Create, edit, or delete bookmarks. 
allow_roles_browseMyServer | Administrator | Bookmarks/Browse My Server.  Browse databases on the local domino server
allow_roles_viewDocumentation | NotAnonymous | View the Documentation interface
allow_roles_manageDocumentation | Administrator | Update the articles in the Documentation view
allow_roles_viewInstalledApps | NotAnonymous | Genesis Apps and Installed Apps.  View the available and installed Genesis applications
allow_roles_installApps | Administrator | Install Genesis applications
