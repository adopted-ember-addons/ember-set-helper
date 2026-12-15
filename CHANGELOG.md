# Changelog






## Release (2026-11-11)

* ember-set-helper 4.0.0 (major)

#### :boom: Breaking Change
* `ember-set-helper`
  * [#79](https://github.com/adopted-ember-addons/ember-set-helper/pull/79) Use plain assignment in set, and add setPath for nested paths (breaking) ([@johanrd](https://github.com/johanrd))

#### :house: Internal
* `ember-set-helper`
  * [#86](https://github.com/adopted-ember-addons/ember-set-helper/pull/86) Setup release-plan for provenance ([@NullVoxPopuli](https://github.com/NullVoxPopuli))
  * [#85](https://github.com/adopted-ember-addons/ember-set-helper/pull/85) Revert "Prepare Release" ([@NullVoxPopuli](https://github.com/NullVoxPopuli))
  * [#84](https://github.com/adopted-ember-addons/ember-set-helper/pull/84) Prepare Release ([@github-actions[bot]](https://github.com/apps/github-actions))
  * [#83](https://github.com/adopted-ember-addons/ember-set-helper/pull/83) Regenerate from @ember/addon-blueprint and update all dependencies ([@johanrd](https://github.com/johanrd))

#### Committers: 3
- GitHub Actions [Bot] ([@github-actions](https://github.com/apps/github-actions))
- Johan Røed ([@johanrd](https://github.com/johanrd))
- [@NullVoxPopuli](https://github.com/NullVoxPopuli)

## Release (2025-10-04)

ember-set-helper 3.1.0 (minor)

#### :rocket: Enhancement
* `ember-set-helper`
  * [#80](https://github.com/adopted-ember-addons/ember-set-helper/pull/80) feat: add index re-export ([@aklkv](https://github.com/aklkv))

#### :memo: Documentation
* [#82](https://github.com/adopted-ember-addons/ember-set-helper/pull/82) Update README.md with index re-export example for strict mode ([@SergeAstapov](https://github.com/SergeAstapov))
* [#74](https://github.com/adopted-ember-addons/ember-set-helper/pull/74) Update README.md with strict mode import example ([@johanrd](https://github.com/johanrd))

#### Committers: 3
- Alexey Kulakov ([@aklkv](https://github.com/aklkv))
- Sergey Astapov ([@SergeAstapov](https://github.com/SergeAstapov))
- [@johanrd](https://github.com/johanrd)

## Release (2024-02-12)

ember-set-helper 3.0.1 (patch)

#### :bug: Bug Fix
* `ember-set-helper`, `test-app`
  * [#67](https://github.com/adopted-ember-addons/ember-set-helper/pull/67) Ensure workspace root is a private unnamed package ([@gilest](https://github.com/gilest))

#### :house: Internal
* `ember-set-helper`, `test-app`
  * [#64](https://github.com/adopted-ember-addons/ember-set-helper/pull/64) Move ci.yml to correct folder ([@MelSumner](https://github.com/MelSumner))
* Other
  * [#65](https://github.com/adopted-ember-addons/ember-set-helper/pull/65) putting it back where it was first ([@MelSumner](https://github.com/MelSumner))

#### Committers: 2
- Giles Thompson ([@gilest](https://github.com/gilest))
- Melanie Sumner ([@MelSumner](https://github.com/MelSumner))

## Release (2024-02-08)

ember-set-helper 3.0.0 (major)

#### :boom: Breaking Change
* `ember-set-helper`, `test-app`
  * [#51](https://github.com/adopted-ember-addons/ember-set-helper/pull/51) Convert to v2 addon, plain function with types ([@johanrd](https://github.com/johanrd))

#### :bug: Bug Fix
* `ember-set-helper`
  * [#55](https://github.com/adopted-ember-addons/ember-set-helper/pull/55) Add template-registry.ts ([@johanrd](https://github.com/johanrd))

#### :house: Internal
* Other
  * [#61](https://github.com/adopted-ember-addons/ember-set-helper/pull/61) moving to release-plan ([@MelSumner](https://github.com/MelSumner))
  * [#54](https://github.com/adopted-ember-addons/ember-set-helper/pull/54) Create dependabot.yml ([@MelSumner](https://github.com/MelSumner))
* `test-app`
  * [#53](https://github.com/adopted-ember-addons/ember-set-helper/pull/53) Add a little CI ([@MelSumner](https://github.com/MelSumner))

#### Committers: 2
- Melanie Sumner ([@MelSumner](https://github.com/MelSumner))
- [@johanrd](https://github.com/johanrd)

## v2.0.1 (2021-05-03)

#### :bug: Bug Fix
* [#33](https://github.com/pzuraq/ember-set-helper/pull/33) Update assertion to match README ([@betocantu93](https://github.com/betocantu93))
* [#32](https://github.com/pzuraq/ember-set-helper/pull/32) Move htmlbars to dev dep ([@nlfurniss](https://github.com/nlfurniss))

#### Committers: 2
- Alberto Cantú Gómez ([@betocantu93](https://github.com/betocantu93))
- Nathaniel Furniss ([@nlfurniss](https://github.com/nlfurniss))

## v2.0.0 (2020-10-27)

#### :boom: Breaking Change
* [#28](https://github.com/pzuraq/ember-set-helper/pull/28) [REFACTOR] Remove template transform ([@pzuraq](https://github.com/pzuraq))

#### Committers: 1
- Chris Garrett ([@pzuraq](https://github.com/pzuraq))


## v1.1.0 (2020-08-31)

#### :rocket: Enhancement
* [#26](https://github.com/pzuraq/ember-set-helper/pull/26) Remove target from assertion to better align with `mut` ([@rwwagner90](https://github.com/rwwagner90))

#### Committers: 1
- Robert Wagner ([@rwwagner90](https://github.com/rwwagner90))


## v1.0.1 (2020-07-17)

#### :bug: Bug Fix
* [#22](https://github.com/pzuraq/ember-set-helper/pull/22) Fix setting a component argument's value ([@boris-petrov](https://github.com/boris-petrov))

#### Committers: 3
- Boris Petrov ([@boris-petrov](https://github.com/boris-petrov))
- Jonathan ([@lljr](https://github.com/lljr))
- Robert Wagner ([@rwwagner90](https://github.com/rwwagner90))


## v1.0.0 (2020-07-11)

Placeholder syntax has been removed in this major release. It was experimental,
and the finding was that it couldn't be generalized in a way that would make
sense in the Handlebars language. Removing it brings this addon more inline with
the future of the language as a whole.

The API has been simplified, and documentation has been updated to reflect the
new API without placeholder syntax.

#### :boom: Breaking Change
* [#20](https://github.com/pzuraq/ember-set-helper/pull/20) [FEAT] Refactor and Simplify ([@pzuraq](https://github.com/pzuraq))

#### Committers: 3
- Andrey Fel ([@andreyfel](https://github.com/andreyfel))
- Chris Garrett ([@pzuraq](https://github.com/pzuraq))
- Julien Palmas ([@bartocc](https://github.com/bartocc))


