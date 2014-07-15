# EMF Developer Wiki

*As with EMF right now, this wiki is very much a work-in-progress.*

## Module Integration

* [Project Balance](https://github.com/Meneth/PB-git), like a father mod to EMF (though EMF is not a sub-mod and functions independently). Development targets PB+EMF as an assumed to be extremely common [part of a] HIP combination. As the main developer of EMF is a PB team member, a lot of EMF code will be directly integrated back into PB as well.
* [SWMH](https://github.com/Aasmul/SWMH), the preferred map, history, culture, and title flags baseline mod to use with EMF.  However, EMF also innately supports using vanilla instead, and it may support alternative maps/histories in the future as well.
* [HIP Duel Engine](https://github.com/thefinestsieve/HIP-Duel-Engine), a HIP version of the Duel Engine with greatly improved robustness and flavor. The HDE shall be directly integrated into EMF: it will be a required component automatically installed by the HIP installer, but it will retain a separate GitHub code repository.
* [HIPCommon](https://github.com/zijistark/HIP), the new mod integration and infrastructure framework for new and up-to-date mods within HIP.

## Content

### Distinguishing Gameplay Principles

* **Coherency.** The user's gameplay experience-- particularly their interaction with other rulers-- should, as much as possible, accurately reflect current circumstances, relationship history, and past outcomes/actions.
* **Flavor.** Users are tired of the same old events and behavior, repeated over and over again. Repetition is toxic to EMF. Game behavior should exhibit a high degree of flavor that is not only *coherent* but also varied. EMF subscribes to the ideal of never playing the same game twice.
* **Plausibility.** While historical accuracy may be a goal for game starting conditions, it is plausibility that is even more important as a game design principle of EMF. With everything EMF adds to the gameplay experience, it will promote highly plausible outcomes.
* **Strategy.** EMF seeks to maximize the number of feasible, *plausible*, and effective strategies that the user may employ under different circumstances throughout a campaign.
* **Challenge.** Compared to vanilla, EMF shall be no walk in the park. EMF seeks to provide a more challenging and rewarding campaign.
* **Quality.** EMF should always be crash-free and enjoy a very low defect rate upon every release, any such defects of which shall always be amended rapidly. While it necessarily will employ advanced features that require more computation and memory than vanilla, high performance shall always be a major priority.

### Features

* **DynLevy**, a levy-raising efficiency curve dynamically-scaled downward with increasing realm size. For all rulers, it takes effect immediately upon changes to a [sub]realm's size with low performance overhead. It's a strong balancing force against "snowballing;" it greatly increases the challenge of major conquest; smaller realms are a greater threat to larger realms-- especially when allied; and vassals are a greater threat to their lieges.

* **Vassal Faction** (name TBD), a mandatory pseudo-faction for all direct, playable vassals of a king- or emperor-tier ruler.  The VF is, in part, the conceptual successor to Project Balance's *Autonomy Faction*. It regularly nominates leadership and takes coherent, consensus-based actions in response to game circumstances. It makes gameplay both as a vassal and a liege more interesting, and it's also central to several game mechanics.

* *Finish this list...*