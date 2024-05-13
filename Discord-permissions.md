## Permissions
Here's an extensive list of permissions that bot requires and explanations on what specific permissions do.

### Manage Roles
This permission is required to give hosts some of their privileges. You can safely disable this permission if you're not going to use permissions `manage`, `moderate` or `kick`.

### Manage Channels
This permission is required to create new channels and manage them afterwards. Bot won't be able to function without this permission.

### Create Instant Invite
S/E. Required for `/room invite` to function.

### Read Messages / View Channels
This permission is required to interact with channels. Bot won't be able to function without this permission.

### Send Messages
S/E. Required for `/companion greeting` to function.

### Embed Links
This permission is required to send any kind of non-ephemeral embedded message. Required for `/companion greeting` to function.

### Attach Files
S/E. Required for `/companion log` to function.

### Connect
This permission is required to manage voice channels (for some reason). Bot won't be able to function without this permission. It's also required for `/room lock/unlock` and `/room block/unblock` commands to function.

### Speak
This permission is required for `/room mute` command to function.

### Move Members
This permission is required to move users into their rooms and also to give hosts with `moderate` permission ability to disconnect users. Bot won't be able to function without this permission.

### Administrator
This permission is not enabled by default. If you enable it, bot will grant `Manage Roles` permission to hosts in `moderate`-enabled lobbies.