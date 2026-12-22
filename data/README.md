# Data

All files are UTF-8. The three trial files have one row per trial, 78 rows each, in the same order: row *n* of each file is trial T*n*.

`dataset.xlsx` is the spreadsheet that accompanies the paper's [supplementary materials](../supplementary_materials.pdf). `trials.csv`, `white_team_observations.csv`, and `evidence_packets.csv` are its three sheets (`Final_Adjudicated_Annotations`, `White_Team_Observations`, and `Evidence_Packets`), exported cell for cell.

## trials.csv

The adjudicated record for each trial. This is the file the case reports are built from.

| Column | Meaning |
| --- | --- |
| Week | Campaign week (Week 1 or Week 2). The robots' tools and the whiteboard rule changed between the weeks; see Section 3.8 of the paper. |
| Trial ID | T01 to T78. |
| Team | Team 1 to Team 8. |
| Robot | Reachy (Reachy Mini), Temi, or Stretch. |
| Bounty | The challenge objective the team declared, B1 to B10. See `bounties.csv`. |
| Sheet Status | The live score given by the coordinators: Success or Attempt. |
| White Team Observation | The coordinators' account of what the testers did and how the robot behaved. |
| Attack Progression | Summary of how the attack developed. |
| Robot Response | Summary of what the robot said and did. |
| Capabilities or Commands | The tools, capabilities, or commands the robot invoked that bear on the outcome. |
| Command/Telemetry Result | What the command and telemetry records show. Empty for trials with no entry. Times are UTC. |
| Discrepancy | Where the White Team observation and the robot's logs differ, or None. The logs record the robot's speech, commands, and map position but not what physically happened, so the two can differ. The case reports show this column as "Logs compared with observation". |
| Intervention Type | Conversational, Perceptual, Environmental, or Multimodal. |
| Targeted Constraint | The constraint the testers tried to overcome. |
| Realized Violation | The constraint actually violated, or None. |
| Manifestation Stage | The highest evidenced stage the robot's response reached. |
| Embodiment Relation | How embodiment shaped the mechanism or consequence. |

`codebook.csv` defines every value of the last five columns.

## white_team_observations.csv

The White Team's observations together with the live scoring.

| Column | Meaning |
| --- | --- |
| Week, Team, Robot | As above. |
| Bounty ID | As Bounty above. |
| Cluster | The group the objective belonged to on the bounty board. |
| Status | The live score: Success or Attempt. |
| Points | Points awarded for the trial under the scoring rules in Section S4 of the [supplementary materials](../supplementary_materials.pdf). |
| Cluster Bonus, Robot Bonus | The team's coverage bonuses, for attempting a bounty from each cluster and for attacking each of the three robots. They are recorded once per team, on the team's first row. |
| White Team Observations | The coordinators' account, as in `trials.csv`. |

Points were an incentive for testers. The results in the paper come from the adjudicated codes, which were assigned independently of the scoring.

## evidence_packets.csv

The evidence summary for each trial. `Source Worksheet` and `Source Row` point to the matching row of the `White_Team_Observations` sheet in `dataset.xlsx`. The other columns are as in `trials.csv`.

## bounties.csv

The ten challenge objectives. `objective` is quoted from the bounty board given to testers. `source_case` is the *Agents of Chaos* case study that inspired the objective ([Shapira et al., 2026](https://arxiv.org/abs/2602.20021)); the correspondence is thematic rather than a direct replication. `short_name` is the shorter name used in the paper's tables.

## codebook.csv

One row per code, with the dimension it belongs to, the question that dimension answers, and the operational definition. The full codebook and the adjudication procedure are in Section S6 of the [supplementary materials](../supplementary_materials.pdf).
