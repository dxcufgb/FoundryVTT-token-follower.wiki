# Following a token

Lets a token follow another token.

## Start and stop

- Select your token and press the **follow key** (default **F**; if F is already used by something else it becomes **Ctrl+F**). Pick the token to follow in the dialog (nearest first).
- Select several tokens to make them all follow the same leader.
- Players can only pick friendly tokens they can currently see; GMs can pick any token. The same rule applies when another module starts a follow through this module's [API](API).
- A token can't follow its own follower (A follows B, B follows A), also not through a longer chain.
- Press the key again with the follower selected to stop following.

## Where the follower goes

- After every move the follower steps into the square **behind** the leader: leader moves east, the follower ends up west of it; leader moves north-east, the follower ends up south-west, and so on.
- If that square is taken or on the other side of a wall (e.g. the leader stops against a wall), the follower takes the nearest free square next to the leader on the leader's side of the wall.
- If a GM moves the leader with unconstrained movement ("ghost mode"), the follower also moves unconstrained, through walls, and still ends up next to the leader on the leader's side of any wall.
- A locked follower token doesn't move after its leader on the scene.

## Across scenes

If the leader goes to another scene (teleport region, Stairways, ...), the follower is moved there too and the view of its player owners who were looking at the old scene follows. Only a GM can switch other users' view this way.

Moving a follower to another scene needs a GM to be logged in.
