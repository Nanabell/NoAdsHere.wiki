 To get started list all Penalties with `?nah Penalties List` which should look somethine like this: 
 ```
1 : InfoMessage @ 1 Points | Default Message
2 : WarnMessage @ 3 Points | Default Message
3 : Kick        @ 5 Points | Default Message
4 : Ban         @ 6 Points | Default Message
 ```
The first Number is the Index of the Penalty
these do not have to correspond to the oder of execution of Penalties.

 In a very rare occurrence this list might be empty,
 if that is the case do `?nah Penalties Restore Default`

### Removing a Penalty
To Remove a Penalty do `?nah Penalties Remove <Index>` whereby index corresponds to the Index of the Penalty.
`?nah Penalties Remove 1` would remove the default InfoMessage
### Adding a Penalty
Likewise removing Penalties works with `Remove` adding is `Add` but here you need more Parameters
`?nah Penalties Add <PenaltyType> <Required-Points> [Message]`. 
**Note:** There can be multiple Penalties at the same Required Points. They will all be Executed when the user Reaches them

Valid `PenaltyTypes` are 
```
none => No Penalty (duno why you would want this but its there)
Info => InfoMessage
Warn => WarnMessage
Kick => Kick the user
Ban  => Ban the user
```

`Required Points` are the ammount of Points a user must have for this Penalty to be Executed.

The `Message` Parameter is optional and can be provided if you dont like the default Message of a Penalty