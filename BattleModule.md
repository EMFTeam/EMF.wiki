## `emf_battle`
_Module focused upon interactive event chains that take place in the midst of battles._

- Duel engine replacement (battle-specific)
  - Organized into two main stages: Scenario setup -> Combat/confrontation
    - Ideally multiple types of both stages, some of which may be exclusive to each other but can otherwise be mixed
    - Scenario choice usually implies a scenario-specific style of conclusion of combat/confrontation, which is perhaps the "third" stage, but it's more like an optional scenario completion handler stage and is still considered to be part of the scenario component
    - See [scenario ideas here](https://github.com/EMFTeam/EMF/wiki/BattleModule-CombatScenarios).
- Interactive command sequences
- Battle/campaign cut-scenes