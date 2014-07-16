# Vassal Faction

## Leadership Nomination

Leadership nomination takes place whenever a new leader of the VF is required or whenever a meeting is called that is either of the standard, periodic type or specifically with the agenda of nominating leadership (e.g., when the VF is first formed, after an active leader's death, etc.).

Leadership is meritocratically-elected.  Each VF member in attendance is considered for leadership (unless they, a player, choose to decline nomination) by every other member according to merit.

### Scoring

All candidates receive *base* and *voting* scores during the leadership selection process.

The *base score* depends upon properties of the member (e.g., their subrealm size, leadership incumbency, etc.), although some of those properties may depend upon certain properties of "relativistic merit" in the context of other members' perspectives. These relativistic base score components especially account for past performance as a leader but also account for such things as basic alignment of principles and critical relationships such as promised support or open hostility. Details about the base score's calculation will be published when they become more concrete.

The *voting score* is a total which depends upon contributions from all other members, _each of which are weighted by those members' own base scores_. AI reasoning regarding the voting score of any given candidate will share some logic with the portion of base score influenced by relativistic merit. However, _all_ of its focus is upon the question, "How much do I want this other character to lead the VF, amongst the available nominees?" Thus, voting score isn't [directly] dependent upon such candidate properties as realm power or tier.

The top 3 candidates, ranked by highest base score, are automatically nominated for voting. The nominee with the highest voting score will become the next leader.

#### Normalized base scores.

Base scores are automatically calculated for each member upon start of the nomination process.  The formula for base scores includes a few different merit components and sums up to some non-negative number.

After the raw base scores have been calculated for each member, the maximum achieved score is found by looping through all members attending the meeting and comparing their score with the largest seen so far. Throughout the loop, the largest scoring character is tracked through a temporary character flag.  Finally, all characters' base merit score is normalized to a decimal number in the range [0, 1.0] by dividing each raw score with the maximum score.

#### Candidacy.

Some meeting attendees with voting power (base scores) may be disqualified from being nominated for leadership, either by choice or due to some other mechanic.  At this stage, the VF members which are actual candidates are flagged as such.

At this point, any players attending the meeting may choose to opt-out of leadership consideration, and this is their first actual interaction with the nomination process.  Those who choose to opt-out of leadership retain their voting power.

In the initial implementation of the VF, all AIs with voting power will automatically be assumed to be candidates.

#### Voting.

A two-stage election process ensues.

##### Nomination.

First, up to 3 nominees are selected from all candidates according to their base score.

Random candidates are selected from graded pools of potential candidates in the same descending range of normalized base scores until either 3 nominees are selected or the range is exhausted.

If a pool is exhausted and 3 nominations haven't yet been reached, the search continues downward into the next graded pool of normalized base score until reaching zero.  The ranges are not necessarily linearly-spaced but are strictly decreasing and cover the full range [1.0, 0].

By the end of this process, the top 3 candidates will have been selected in order (more or less) of base merit. If a player is at the meeting, they should receive events about each nominee's selection with event texts randomly varied by relationship to the player and the properties of the candidate.  These will fire *after* all candidates have been selected to suit the informed interactive-immediate event chain style.

According to their rank, the 3 nominees will each receive some prestige and perhaps other minor bonuses.

##### Election (voting score).

Next, all meeting attendees with voting power will then receive an event in which they must choose between the nominees or simply abstain.  Their choice, in the case of the AI, will be informed by their unique relationship to the nominee.  Any players, of course, may arbitrarily choose between the 4 options.

The choices all contribute to the total voting score of a nominee, each scaled by the meritocratic voting power of the voter or zero in the case of the choice to abstain.  The AI will never abstain.

As there are a maximum of 3 nominees, no score normalization or approximate ordered selection is required to determine the new leader.  Only 6 or fewer possible orderings exist, and this can be efficiently triggered exactly.

Nevertheless, the scores are normalized by the new leader's score (the maximum). According to their normalized voting score, the nominees will each receive an approximately proportional amount of prestige.

In total, only 2 player-visible events are technically required when players are involved, one of which could be automated (never let the player opt-out of leadership consideration).  Though the technical process described is formal, the in-game narrative definitely need not be.