Kerbal Interstellar Technologies (KIT) is the new name of a work in progress overhaul of Kerbal Space Program Interstellar Extended (KSPIE).

It aims improve upon KSPIE in the following player-facing ways:

- Removal of Megajoules and sticking with stock Electric Charge.
- Difficulty configuration screen to increase player flexibility in playing how they want to.
- New art work models, parts.
- Handles overheating situation in a central way, hopefully leading to less unplanned rapid deconstruction events. 
- (Planned) Improvements to the beamed power network code
- (Planned) WasteHeat handling improvements
- (Planned) Art work improvements (this is more a note to myself)
  - garoand_ran: Adding feature to a motorized receiver able to lock targeted transmitter on beamed power so it'll be facing all the time (if there is no obstruction)

It also gives the developers a chance to make (otherwise) save game breaking changes.

Behind the scenes there are also plenty of changes:

- A dynamic resource scheduler that can generate and provide resources to parts on demand. An example might be "a Beamed Power laser requests 3000 EC/second", and a Thermal Electric Generator (TEG) can provide that resource. However, the TEG requires 300 Thermal Power/second (TP). A reactor can provide 300 TP (when it consumes it's fuel). So, what happens next is that the reactor consumes it's fuel, generates the Thermal Power. The Thermal Electric Generator runs, and consumes the 300 TP, and generates the 3000 Electric Charge.

The Beamed Power laser finishes running, and the next part runs.

- Reduction of PartModule counts by simplifying (or in some cases, hopefully removing entirely) some PartModules that were previously repeated many times per part. This will helpfully improve performance and frame rate. It can be tricky to do this retroactively without plenty of testing to ensure that saved games don't break.

- Code quality cleanups. KSPIE has had many contributors over the years, with different programming styles, different design decisions, different language features being used, so on and so fourth. KIT has been cleaned up and made more consistent compared to KSPIE.