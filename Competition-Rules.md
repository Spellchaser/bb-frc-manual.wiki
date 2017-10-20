# Game Description

Welcome to the Robo-Lexington Cup, the premier robot soccer event within a 2 block radius of 731 Lexington! Two teams of one or two robots (we haven't made up our minds yet) will compete in a round robin tournament to
see who will emerge victorious! (and win many snacks).

Each match will consist of a 30 second autonomous period, followed by a 3 minute teleoperated period. Teams score 1 point for every goal scored (move the ball to the opponents goal post) in teleoperated mode, and 3 points for
every goal scored in autonomous mode! A team that manages to move the ball past their penalty line during autonomous mode gets 1 point, and moving a ball into the penalty box gets 2 points.

## Rules
### `FIELD`
#### Dimensions of the `FIELD`
The playing `FIELD` is 80" x 45". The `FIELD` is marked by a white line on each of the shorter sides, and the walls of the `FIELD`. There is an outer area 6.5" beyond the white line that indicates the out-area.
#### Walls
Walls are placed all around the `FIELD`, including behind the `GOALS` and out-area. The walls are approximately 3" high and painted matte black.
#### `GOALS`
The `FIELD` has two `GOALS`, centered on each of the shorter sides of the playing `FIELD`. The `GOAL` inner space is 20" wide, 5" high and 3" deep, and box shaped. The front end of the `GOALS` are positioned over the white line
marking the limits of the `FIELD`.
#### Floor
The floor of consists of the finest, unpainted plywood we had on hand. And electrical tape.
#### Center Line
The center of the `FIELD` is marked with a green line 46.5" from either short wall.
#### `PENALTY AREAS`
In front of each `GOAL` there is a 12" wide and 35" long penalty area. The `PENALTY AREAS` are marked by a black line. The far edge of each `PENALTY AREA` (the edge closest to the center of the `FIELD`) is marked by a red line
spanning the entire width of the `FIELD`. This is the `BASE LINE`.
### `ROBOT`
#### `ROBOT` Dimensions
`ROBOT` dimensions CANNOT exceed 10" by 10" (width x length). The `ROBOT` can be of unlimited height (although, why would you do that?).

If a `ROBOT` has a dedicated area for catching the ball, it must NOT exceed 2" in width.

#### Material
`ROBOTS` should be constructed primarily out of cardboard and popsicle sticks, with the allowable adhesives being hot glue, Elmer's all purpose, or tape.

### Gameplay
#### Overview
During each `MATCH`, two `TEAMS` (a `TEAM` is a cooperative of 1 or 2 robots) attempt to score as many goals as they can into the opponents goal.
There are always 2 `BALLS` in play at any one time, and when a goal is scored, the ball is returned to the center of the field of play.
#### Phases
Each `MATCH` is divided into three periods. 
1. The first period, called `AUTO`, is the first 30 seconds of a match in which `ROBOTS` operate without human control. During this period, robots attempt to score goals, or move a `BALL` into the `PENALTY BOX` or past the `BASE LINE`.
1. `TRANSITION` is the second period in a MATCH and is used for officials to transition the robots into teleoperated mode. This should not take longer than 30 seconds.
1. `TELEOP` is the third period in a `MATCH` and is 3 minutes long. During this period, drivers may operate robots remotely to retrieve balls from the field and score goals, or defend against their opponents.
#### Match setup
Each `MATCH` consists of at least 3 minutes and 30 seconds of gameplay, as well as pre-, post- and intra-MATCH time for setup, transition and reset of the field. During field reset, the field is cleared of robots from the `MATCH` that
just ended. The `ROBOTS` for the following `MATCH` must be placed in position and ready to operate before the start of the next `MATCH`. `STAFF` reset the `FIELD` elements (if any) during this time.

Each `MATCH` begins with each robot being placed in a corner of the `FIELD`, on their side. Each `ROBOT` must be touching two of the walls at the start of a `MATCH`. A `BALL` will be placed in contact with a `ROBOT` at this point as well.
#### Scoring
`TEAMS` are rewarded for accomplishing various actions including autonomous movement, `BALL` placement or moving a ball into an opponents `GOAL`.
##### `AUTO` Scoring
* Each `ROBOT` that breaks the `BASE LINE` vertical plane by the end of the `AUTO` phase scores 1 point.
* Each `ROBOT` that positions a `BALL` within the bounds of the `PENALTY AREA` by the end of the `AUTO` phase scores 2 points. The `BALL` must be remain within the `PENALTY AREA` by the end of `AUTO` phase for this to count.
* Each `ROBOT` that scores a goal (moves a ball into the opponents `GOAL`) by the end of the `AUTO` phase scores 5 points.
##### `TELEOP` Scoring
* Each `ROBOT` that scores a goal (moves a ball into the opponents `GOAL`) scores 1 point.
#### Rule Violations
Upon a rule violation, one or more of the penalties below will be assessed.
* **FOUL**: 1 point credited towards opponent's total score
* **TECH FOUL**: 5 points credited towards opponent's total score
* **YELLOW CARD**: A warning issued by the referee for egregious `ROBOT` or team member behavior or rule violations. A subsequent YELLOW CARD within the same tournament phase will lead to a RED CARD.
* **RED CARD**: A penalty assessed for egregious `ROBOT` or team member behavior, or rule violations, which results in a `TEAM` being disqualified for the `MATCH`.

### Game Rules
#### Before the `MATCH`
When placed on the `FIELD` for a `MATCH`, each `ROBOT` must be:
* In compliance with all `ROBOT` rules
* the only item left on the `FIELD` by the `DRIVE TEAM`
* Set on the floor
* In contact with at least 2 `WALLS`
* In contact with at most 1 `BALL`
#### `ROBOT` to `ROBOT` interactions
* **Opponent in the `PENALTY AREA`: don't touch them.** `ROBOTS` may not contact an opposing `ROBOT`, regardless of who initiates the contact, if the opposing `ROBOT` is fully enclosed in the `PENALTY AREA`. A violation of this
results in a TECH FOUL.
* **Don't hurt the other `ROBOT`.** Strategies aimed at the destruction or inhibition of `ROBOTS` via attachment, damage, tipping, entanglements are not allowed. A violation of this results in a FOUL and YELLOW CARD. If harm or
incapacitation occurs as a result of the strategy, RED CARD.
* **There's a 5-count on pins.** `ROBOTS` may not pin an opponent's `ROBOT` for more than 5 seconds. A `ROBOT` will be considered pinned until the `ROBOTS` have separated by at least 6 inches. The pinning `ROBOT` must then
wait at least 3 seconds before attempting to pin the same `ROBOT` again. A violation of this results in a FOUL, plus an additional FOUL for every 5 seconds in which the situation is not corrected. If extended and egregious,
RED CARD.
#### FIELD Interaction
A `ROBOT` may not be in their opponent's `PENALTY AREA` for more than 5 seconds. A `ROBOT` being pinned is exempt from this rule. Once the pin is over, the 5 second count begins.
#### `BALL` Interaction
`ROBOTS` may not control more than one `BALL` at a time. A violation of this is a FOUL. If used for strategic gain, TECH FOUL and YELLOW CARD.

Moving or positioning a `BALL` to gain advantage is considered "control". Examples include, but are not limited to:
* "Carrying" (holding a `BALL` inside a `ROBOT`)
* "Herding" (intentionally pushing a `BALL` to a desired location or direction)
* "Trapping" (holding a `BALL` against a `FIELD` element in an attempt to shield or guard it)

Examples of interaction with `BALLS` that are not "control" include, but are not limited to:
* "Bulldozing" (inadvertent contact with `BALLS` while in the path of the `ROBOT` moving about the `FIELD`)
* "Deflecting" (being hit by a `BALL` that bounces into or off of a `ROBOT`)

If a `BALL` becomes lodged in or on a `ROBOT`, it will be considered controlled by the `ROBOT`.