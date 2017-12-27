**\* Please note that the Admin Commands will only be available to staff members**
#### Syntax
* `<>` _Required_
* `[]` _Optional_
* `<]` _Required/Optional depending on prior argument provided_
* In most cases, the order you enter the command arguments isn't important.

## Modify
#### Description
Modifies several aspects of the horse you have selected.
#### Usage
`/horses modify <set|get|add|toggle> <modifier> [value]`
#### Arguments
* `<set|get|add|toggle>` _Set, get, add or modify a value about the horse._
* `<modifier>` _The modifier to change._
* `[value]` _The new value._
#### Modifiers
* `jump` _`get`/`set` the horse's jump in Ft._
* `speed` _`get`/`set`the horse's speed in Mph._
* `division` _`get`/`set` the horse's division._
   * Divisions from 1-8, 1 being the highest and 8 being the lowest.
* `discipline` _`get`/`set` the horse's discipline._
   * `all_round, barrel_racing, classical_dressage, combined_driving, cow_roping, dressage, endurance, equitation, eventing, flat_racing_short, flat_racing_long, harness_racing, horseball, hunter, in_hand, liberty, pleasure_driving, pole_bending, polo, reining, scurry_driving, show_jumping, skyborne, steeplechase, trail_riding, western_pleasure`
* `coat` _`get` the coat of the horse._
* `coat-json` _`get`/`set` the coat of the horse in JSON format._
* `coat-compact` _`get`/`set` the coat of the horse in COMPACT format._
* `coat-color` _`set` the coat-color of the horse._
   * Use tab auto-complete to set the coat-colors.
* `coat-modifier` _`set` the coat-modifier of the horse._
   * Use tab auto-complete to set the coat-modifiers.
* `coat-style` _`set` the coat-style of the horse._
   * Use tab auto-complete to set the coat-styles.
* `breed` _`get`/`set` the breed of the horse._
   * Use tab auto-complete to set the breed(s).
* `gender` _`get`/`set` the gender of the horse._
   * `male, female`
* `gelding` _`get`/`set` the gelding state of the horse._
   * `true, false`
* `invulnerable` _`get`/`set` the invulnerable state of the horse._
   * `true, false`
* `lock` _`get`/`set` the lock state of the horse._
   * `true, false`
* `age` _`get`/`set` the age of the horse._
   * Age is in years.
* `agelock` _`get`/`set` whether the horse is age locked._
   * `true, false`
* `fertility` _`get`/`set` the fertility of the horse._
   * 0 - 100.
* `level` _`get`/`set` the level of the horse._
   * 0 - 150 (Default level cap).
* `stamina` _`get`/`set` the stamina of the horse._
   * 0 - 150 (Default stamina cap, stamina will only go as high as the level).
* `relationship` _`get` the amount of relationships the horse has. `set` yours or another player's relationship with the horse.
   * 0 - 100, `u:player` to specify the player.
* `shoe` _`get`/`set` the shoe of the horse._
   * `general, fullered_front, rim, slider, sliderette, egg_bar, patent_bar, toe_grab, aluminium_race_plate, comfort_fit, aluminium, heart_bar, concave, steel`
* `parent` _`set` the parent of the horse to another horse on your list via it's barnname._
* `height` _`get`/`set` the height of the horse._
   * Setting the height also adjusts the weight accordingly.
* `tag` _`add` tags to the horse._
   * `first_horse, public, registered, rescue, original, legendary`
* `traits` _`get`/`set` traits of the horse._
   * `[trait 1] [trait 2] [trait 3]`, Use tab auto-complete to set the traits.
* `genetic-potential` _`get`/`set` the genetic potential of the horse._
* `form` _`add` a form to the horse._
   * Use tab auto-complete to add a form.
* `pregnancy` _`get`/`set` modifiers of the horse's pregnancy._
   * `complicated, miscarriage, now, stillborn, twins`
* `tier` _`get`/`set` the tier of the horse._
   * This only applies to horses that have the `original` tag. 
* `unrideable` _`get/set` changes whether the horse is rideable or not._  