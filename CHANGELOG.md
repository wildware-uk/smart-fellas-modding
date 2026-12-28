# Changelog

What changed in the Smart Fellas scripting API, its examples and its wiki, newest first.

## 1.17.0

Two calls added; scripts written for 1.15.0 and 1.16.0 work as they did. It needs a game that knows
API 1.17.0.

- `game.suddenDeath(on, line?)`: the round goes on with no time limit. "Sudden death" shows in the
  clock's place, and a banner tells everyone, with your own line on it if you give one.
- `game.leaveOneFoodPatch()`: all the food goes but one patch, which the game picks, and none grows
  anywhere else for the rest of the round.

## 1.16.0

A pick added; scripts written for 1.15.0 work as they did. It needs a game that knows API 1.16.0.

- `game.toolPicks` takes `"adrenaline"`: the adrenaline shot, which speeds up a diver's swimming and
  reloading for a few seconds. Until a script calls `game.toolPicks`, divers may pick all five tools.

## 1.15.0

A pick renamed. It needs a game that knows API 1.15.0.

- `game.toolPicks` takes `"olfactometer"` in place of `"radar"`: the same tool, a pulse that shows
  divers where the octopuses' food is, under its new name. `"radar"` is gone with no stand-in: a
  script that passes it stops with an error naming the four picks.

## 1.14.0

A pick added; scripts written for 1.0.0 to 1.13.0 work as they did. It needs a game that knows API
1.14.0.

- `game.toolPicks` takes `"radar"`: the food radar, a pulse that shows divers where the octopuses'
  food is. Until a script calls `game.toolPicks`, divers may pick all four tools.

## 1.13.0

A call added; scripts written for 1.0.0 to 1.12.0 work as they did. It needs a game that knows API
1.13.0.

- `game.finalClock(on)`: the round's clock turns red and beats once a second for everyone, with a
  short warning sound, for a last stand. The "one minute left" warning stays quiet while it shows.
  It changes only the look: set the time with `game.setTimeLeft`. Each round starts plain.

## 1.12.0

Calls added; scripts written for 1.0.0 to 1.11.2 work as they did. Each needs a game that knows API
1.12.0.

- Octopus abilities: `game.registerAbility` can give the octopuses one ability, in slot 3 (their
  Squirt key). It is a jet of plain water that goes wherever they aim, out to its `range` or the
  first rock or body in its way, and costs `energy`. `game.onAbility` hears who it met, or `null`.
- `player.blanch(seconds)`: an octopus flashes white for a moment, for everyone to see.
- `game.freeForAll(true, team)`: only that team's players play alone; the others stay teams.
- `game.toolPicks(...picks)`: which of the sensor, the trap and the hand net divers may pick for
  their tool key.
- `player.allow("squirt", false)` switches the octopuses' ability off for one player, as for
  their other skills.
- A type change: `onAbility`'s target is now `Player | null`, as an octopus's jet may meet nobody.
  On a mode's own team it is never `null`, but a TypeScript script with strict null checks that
  reads it in `onAbility` must now check it first. `onAbilityLand`'s target is unchanged.

## 1.11.2

Nothing changed for scripts; a fix to 1.11.1's notes.

- Clams don't grow on a rig's steel after all: only mussels and crabs do. A clam spawned near the
  beams grows on the nearest rock instead.

## 1.11.1

Nothing removed; scripts written for 1.0.0 to 1.11.0 work as they did.

- Mussels: a new food that grows on the steel of The Oil Rig's beams. `game.onEat` can now say
  `"mussel"`, and `FoodKind` has it. Scripts can't spawn mussels. Crabs spawned near a rig's beams
  can grow on its steel.

## 1.11.0

Calls added; scripts written for 1.0.0 to 1.10.0 work as they did. Each needs a game that knows API
1.11.0.

- Round events: once or twice a hunt something happens to everyone at once, starting with the Tuna
  Rush. `game.roundEvents(on)` turns them off or on for a mode, whatever the lobby says.

## 1.10.0

Calls added; scripts written for 1.0.0 to 1.9.0 work as they did. Each needs a game that knows API
1.10.0.

- Hunt countdown: as each hunt starts, divers now float at the sea's surface for 10 seconds before
  they may dive. `game.diveCountdown(seconds)` makes it longer or shorter, and 0 turns it off.

## 1.9.0

Calls added; scripts written for 1.0.0 to 1.8.1 work as they did. Each needs a game that knows API
1.9.0.

- Motion sensors: `game.sensorLimit(count, who?)` sets how many sensors a diver may have out at
  once, for every diver or only for turned divers.
- Wiki: the roles example on Game modes gives turned divers one sensor.

## 1.8.1

No new calls: examples and the wiki only.

- The showcase mode, King of the Reef, now shows calls from 1.2.0 to 1.8.0 too: a vote for the
  hill, a light over it, a crown marker riding on the leader, who can't ink, a leading bot playing
  easy, the last player hidden while the hill moves, the hill settling on the ground with a ray, the
  water darkening at the end, and round wins kept in `player.data`.
- Wiki: an overtime example on Game modes, a `game.raycast` example on Rays and the ground, and
  on How scripts run, roughly what each kind of call costs of a tick's work.

## 1.8.0

Calls added; scripts written for 1.0.0 to 1.7.0 work as they did. Each needs a game that knows API
1.8.0.

- Invisible players: `player.setInvisible(true)` hides a player from everyone else (no other PC is
  sent their body), and `player.invisible` reads it on the host.
- Wiki: an example on Players.

## 1.7.0

Calls added; scripts written for 1.0.0 to 1.6.0 work as they did. Each needs a game that knows API
1.7.0.

- Bot levels: `player.setBotLevel(level)` makes one bot play `"easy"`, `"normal"` or `"hard"` from
  now on (a new type, `BotLevel`), and `player.botLevel` reads it on the host.
- Wiki: the bots example on Game modes sets levels.

## 1.6.0

Calls added; scripts written for 1.0.0 to 1.5.0 work as they did. Each needs a game that knows API
1.6.0.

- Markers on players: `MarkerSpec` takes `on: player` in place of `at`, and the marker rides over
  them. A screen shows it only while it is sent that player's body.
- The objects a call takes (a marker's, a widget's, a menu's, the water's, a light's, a team's, an
  ability's, and points) are read for the values they hold themselves. A value that comes from a
  getter, from the object's prototype or through a `Proxy` reads as left out, and a script's own code
  never runs inside a call. Object literals and `Vec` points work as before.
- Wiki: an example on HUD widgets and markers.

## 1.5.0

Calls added; scripts written for 1.0.0 to 1.4.0 work as they did. Each needs a game that knows API
1.5.0.

- The water: `game.setWater(spec, seconds?)` changes its colour, how far anyone sees through it and
  how bright it is, fading in over the seconds given (a new type, `WaterSpec`);
  `game.resetWater(seconds?)` gives back the map's own.
- Lights: `game.light(id, spec)` puts up a coloured light in the world, or moves or changes it (a
  new type, `LightSpec`); `game.removeLight(id)` takes it down. At most 16 at once.
- Wiki: a new page, Water and lights, with examples.

## 1.4.0

Calls added; scripts written for 1.0.0 to 1.3.0 work as they did. Each needs a game that knows API
1.4.0.

- Menus: `game.menu(id, spec, viewers?)` opens a card of 2 to 5 choices (a new type, `MenuSpec`)
  that players pick with the number keys 1 to 5; `game.removeMenu(id, viewers?)` closes it.
- `game.onChoose(handler)` hears each pick: the player, the menu's id, the choice's place and its
  text.
- `game.vote(spec, viewers?)` asks a question as a menu and settles with how it came out (new types,
  `VoteSpec` and `VoteResult`).
- `game.endRound(winner, why?, text?)` takes the script's own line for the results; `why` may be
  `null`.
- Wiki: a new page, Menus and votes, with examples.

## 1.3.0

Calls added; scripts written for 1.0.0 to 1.2.0 work as they did. Each needs a game that knows API
1.3.0.

- Rays through the map: `game.raycast(from, to)` settles with where a straight line first meets the
  map's rock, sand or pieces (a new type, `RayHit`), or null. Players and creatures are let through.
- Built on it: `game.lineOfSight(a, b)` and `game.groundBelow(point)`.
- `game.playArea`: the box players swim in (a new type, `PlayArea`).
- Wiki: a new page, Rays and the ground, with examples.

## 1.2.0

Calls added; scripts written for 1.0.0 and 1.1.0 work as they did. Each needs a game that knows API
1.2.0.

- `player.allow(skill, allowed)` switches one player's dash, ink, grab, smell or gun off, or back
  on, until the round ends; `player.allowed(skill)` reads it back. A new type, `Skill`, names them.
- `player.data`: a store of values for one player, kept from round to round for the whole match.
  The store's calls now have a type of their own, `Store`.
- Wiki: the Players page explains both, with examples.

## 1.1.0

Calls added; scripts written for 1.0.0 work as they did. Each needs a game that knows API 1.1.0.

- Helpers in every script: `Vec` (maths on points), `Maths` (clamp, lerp, remap and more), `Random`
  (random numbers from a seed, the same on every PC), `Ease` and `tween` (smooth movement over
  time), `StateMachine` (named phases, one at a time), `store` (values for this round, emptied as
  each round starts) and `log` (a line in the game's log).
- Finding things near a point: `game.playersNear`, `game.nearestPlayer`, `game.creaturesNear` and
  `game.nearestCreature`.
- On screen, for everyone, one team or one player: `game.announce` (big text in the middle),
  `game.widget` and `game.removeWidget` (text, bars, counters and countdowns on the left), and
  `game.marker` and `game.removeMarker` (markers in the world, seen through rock).
- For one player: `player.setSpeed` and `player.speed`, `player.playSound` and `player.announce`.
- `game.playSoundForTeam`: a sound for one team only.
- New events: `game.onDash`, `game.onInk`, `game.onGrab` and `game.onShoot`.
- A new example mode, King of the Reef (`examples/showcase_mode`), that uses most of the above.
- Wiki: new pages Helpers, Finding things, and HUD widgets and markers; a Helpers reference page.

## 1.0.0

- The scripting API for Smart Fellas maps and game modes in a repository of its own: the types file,
  the map script examples, the game mode template and the wiki.
