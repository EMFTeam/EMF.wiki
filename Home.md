# EMF Developer Wiki

## Module Integration

* [ProjectBalance](https://github.com/Meneth/PB-git), like a father mod to EMF (though EMF is not a sub-mod and functions independently). Development targets PB+EMF as an assumed to be extremely common [part of a] HIP combination. As the main developer of EMF is a PB team member, a lot of EMF code will be directly integrated back into PB as well.
* [SWMH](https://github.com/Aasmul/SWMH), the preferred map, history, culture, and title flags baseline mod to use with EMF.  However, EMF also innately supports using vanilla instead, and it may support alternative maps/histories in the future as well.
* [HIPDuelEngine](https://github.com/thefinestsieve/HIP-Duel-Engine), a HIP version of the Duel Engine with greatly improved robustness and flavor. The HDE shall be directly integrated into EMF: it will be a required component automatically installed by the HIP installer, but it will retain a separate GitHub code repository.
* [HIPCommon](https://github.com/zijistark/HIP), the new mod integration and infrastructure framework for new and up-to-date mods within HIP.
* *VIETImmersion integration remains TBD, as the project is on hiatus.*

## Content

### Mechanics

#### Core

* DynLevies, a levy-raising efficiency curve dynamically-scaled down with increasing realm size, for all rulers that takes effect immediately upon changes to a subrealm's size, with extremely low overhead. Strong balancing force against "snowballing," greatly increases difficulty of major conquest, smaller realms are a greater threat to larger realms-- especially when allied.

### Event Series

#### Battlefield

* *Description of the actual behemoth goes here.*
* **Code generation:** Due to the high degree of custom types of variation and highly complex, combinatorically-wild flow of possible event sequences among these custom variations, the entire event chain series will actually be written in Perl combined with event templates and localisation snippets in external text files. I will directly code the variation dimensions, event generation, and logic for things like rounds of pursuit upon retreating infantry as a light cavalry commander directly in an inline mix of Perl and Paradox script.  The code generation and supporting text templates, like all EMF code generation (soon), will be shipped along with the mod and tracked directly in the EMF repository rather than spanning multiple.

##### Acts
