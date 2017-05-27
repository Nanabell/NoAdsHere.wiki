# How nah works
## Detection
Nah's detection of ads is handled by Regex. I'm definitely no master with regex though i've tried
to make them as accurate as i can do with my limited knowledge.

Instant Invite:
```
(?:(?i)discord(?:(?:\.|.?dot.?)(?i)gg|app(?:\.|.?dot.?)com\/invite)\/(?<id>([\w]{10,16}|[a-zA-Z1-9]{4,8})))
```
Youtube: 
```
(?i)youtu(?:\.(?i)be|be\.com)\/(?:.*v(?:\/|=)|(?:.*\/)?)([a-zA-Z0-9-_]+)
```

Twitch:
```
stream: (?i)twitch\.(?i)tv\/(#)?([a-zA-Z0-9][\w]{2,24})
videos: (?i)twitch\.(?i)tv\/(?i)videos\/(#)?([0-9]{2,24})
clips:  (?i)clips\.(?i)twitch\.(?i)tv\/(#)?([a-zA-Z0-9][\w]{4,50})
```

## Penalties
Penalties for users are handled by a point based System. Each time a user tries to advertise and nah detects that
the user gets a point. Penalties are set up to trigger at a set ammount of points. For example the default InfoMessage
is set to 1 point, meaning that after the first violation the user will go from `0` to `1` point and the InfoMessage will trigger. You can setup your Penalties how you want. For more Information on that please refer to the Penalties page.
