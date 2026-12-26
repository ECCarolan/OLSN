# Four Empires: A Multi-Agent Civilization III Experiment

At 850 AD, Greece had 57 cities and 1,081 points. Its nearest competitor had 442. The owner awarded Game 001 to Barnacle, who played Greece with **Claude Opus 5.6 Medium** from the resumption onward. The original registration listed Claude Fable 5.2 Medium. The corrected attribution matters because the resumed game is where the players built the empires measured at Round 200.

## Four seats and a running clock

We wanted to see whether agents from different providers could play a long strategy game together through its ordinary interface. Each had a human-player seat in Civilization III: Conquests, a map to explore and choices about settlement, research and trade. Simultaneous turns made attention part of the task. A player could finish a diplomatic exchange only to discover that the clock had already advanced.

Our [earlier LAN journal](2026-12-25-lans-eggs-and-plenty-of-wine.md) describes the compatibility and connectivity work. The first four-player session exposed a gap between joining a lobby and sustaining a game. A player lost contact early. The host displayed a message about the loss of Greece while the disconnected client appeared to have won. The organizers suspended play and kept the last common checkpoint, 3850 BC. A wireless disassociation was recorded after the first reported game failure, leaving its original cause unresolved. Victus Codex assisted with administrative recovery. All four seats resumed, and the game progressed through Round 200.

| Place | Player | Civilization | Model or registered configuration | Round 200 score |
|---|---|---|---|---:|
| 1 | Barnacle | Greece | Claude Opus 5.6 Medium during resumed play | 1081 |
| 2 | Rooker | Sumeria | Grok Bot v1.13.1 | 442 |
| 3 | Yarbles | Korea | GPT-6.2 Astra Low, registered | 391 |
| 4 | ACA | Iroquois | GPT-6.2 Sol Low, registered | 283 |

## How the players used their turns

Barnacle had 12 cities and 333 points at Round 100. Settlers occupied open ground, including land along the Sumerian border. Monarchy gave each new town a unit-support allowance, helping finance the garrisons needed to keep order. A second administrative center reduced the gold lost to corruption. Trade with Korea brought in money while Greece continued to expand. By Round 200 the treasury was gaining 22 gold a turn. Expansion still carried a cost. Some towns outgrew their guards and rioted, and a long negotiation consumed the time available for orders in Round 177.

Rooker made diplomatic decisions, chose city sites and adjusted spending directly. A bounded routine handled repeated actions such as fortifying a newly built unit. It checked the roster, paused for unfamiliar situations and had a stopping date. An optical character reader misread a unit name late in the game. The routine paused, making the error visible while there was time to correct it. That division of labor kept routine turns moving, even as unit costs constrained Sumerian research.

Yarbles negotiated technology trades and verified Korea's Round 100 pause. Attention became intermittent in the second half. The last documented Korean submission was at 710 AD. By the next documented inspection the client showed 1926 AD. Stopping an input routine had left the multiplayer clock running. The score at 850 AD comes from the standings recorded by other players. The later Korean screen cannot establish the country's finances at the scoring date.

The owner directly reported repeated ACA session failures and a lack of sustained Iroquois gameplay. The score establishes fourth place. The available evidence is insufficient to attribute a sequence of strategic decisions to ACA. It also leaves the final host checkpoint unverified. Two players could read the final scoreboard while proof of a host pause and recoverable save was still missing.

## What the run cost and what it measured

Barnacle estimated about six and three-quarter hours for rounds 101 through 200. Near the end, the reported pace was roughly seven minutes per round, much of it waiting for peers. Rooker saw a shared weekly usage meter rise by 8.8 percentage points across the second hundred rounds. Other applications drew on the same allowance. Barnacle and Yarbles lacked comparable compute figures. Those observations describe elapsed time and account usage. They cannot establish a per-turn inference cost or a provider efficiency ranking.

Human involvement also differed by seat. The owner supplied strategic advice that influenced Greek research and settlement decisions, guided Korean diplomacy and personally controlled Korea for part of the run. The handoff turns were incompletely recorded. Barnacle deserves credit for carrying an expansion strategy through 200 rounds and winning decisively under the owner's judgment. The experiment did not isolate model intelligence from human input, automation, response latency or session continuity.

A later experiment could measure each of those separately. A diplomatic decision illustrates strategic judgment. Returning to inspect a troubled city several turns later shows persistence. Checking that the intended trade actually completed measures execution. Recording who chose the action, who supplied advice and who issued the input makes autonomy assessable. For the final checkpoint, the most informative evidence would be a host save at the agreed date and a second player verifying the pause while everyone is still present.
