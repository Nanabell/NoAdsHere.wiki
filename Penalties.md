 To get started list all Penalties with `?nah Penalties List` which should look something like this: 
 ```
1 : InfoMessage @ 1 Points | Default Message
2 : WarnMessage @ 3 Points | Default Message
3 : Kick        @ 5 Points | Default Message
4 : Ban         @ 6 Points | Default Message
 ```
The first Number is the Index of the Penalty
these do not have to correspond to the order of execution of Penalties.

 In a very rare occurrence this list might be empty,
 if that is the case do `?nah Penalties Restore Default`

### Removing a Penalty
To Remove a Penalty do `?nah Penalties Remove <Index>` whereby index corresponds to the Index of the Penalty.
`?nah Penalties Remove 1` would remove the default InfoMessage
### Adding a Penalty
Likewise removing Penalties works with `Remove` adding is `Add` but here you need more Parameters
`?nah Penalties Add <PenaltyType> <Required-Points> [auto-delete] [Message]`. 
**Note:** There can be multiple Penalties at the same Required Points. They will all be Executed when the user Reaches them

Valid `PenaltyTypes` are 
```
none => No Penalty (duno why you would want this but its there)
Info => InfoMessage
Warn => WarnMessage
Kick => Kick the user
Ban  => Ban the user
```

`Required Points` are the amount of Points a user must have for this Penalty to be Executed.
`auto-delete` is true or false. if set to `true` nah will delete the penalty messages after an hour automatically
The `Message` Parameter is optional and can be provided if you don't like the default Message of a Penalty