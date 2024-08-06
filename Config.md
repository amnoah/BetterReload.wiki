# Settings

### log-messages

This is a boolean value that decides whether or not messages sent to players should also be logged to console.

Default:
```yml
log-messages: true
```

# Messages

### start-reload-message

This a string that is sent to CommandSenders when `/reload` is run.

Default:
```yml
start-reload-message: '&b&lBR > &r&7Starting reload...'
```

### end-reload-message

This is a string that is sent to CommandSenders when `/reload` is finished.

Default:
```yml
end-reload-message: '&b&lBR > &r&7Reload finished in &b%ms% &7ms!'
```

### error-message

This is a string that is sent to CommandSenders if a plugin throws a Throwable during `/reload`.

Default:
```yml
error-message: '&b&lBR > &r&cAn error occurred while reloading! Please check console for more info!'
```

### plugin-not-supported-message

This is a string that is sent to CommandSenders when a parameter of the `/reload` command doesn't resolve to a supported plugin.

Default:
```yml
plugin-not-supported-message: '&b&lBR > &r&cCould not find a reload listener for &b%input%&c!'
```

# Commands

When `/reload` is run without any parameters, BetterReload will also optionally run commands before and after the event is sent to plugins.

## Console Commands

These are commands that will be sent when console runs the `/reload` command. 

These commands must start with either `PRE:` or `POST:`, occurring before and after the event is sent out respectively.

Default:
```yml
console-commands:
  - 'PRE:essentials reload'
  - 'POST:say Reload finished!'
```
## Player Commands

These are commands that will run when a player runs the `/reload` command. 

These commands must start with either `PRE:` or `POST:`, occurring before and after the event is sent out respectively.

Next, these commands must include either `CONSOLE:` or `PLAYER:` to determine whether the command should be sent from console or from the player who initiated the reload respectively.

Default:
```yml
player-commands:
  - 'PRE:CONSOLE:essentials reload'
  - 'POST:PLAYER:msg %ReloadCommandSender% it''s done!'
```