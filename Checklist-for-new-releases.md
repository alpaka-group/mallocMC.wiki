### Prior to the release
* check if the milestone is fulfilled
* move unfinished items to new milestone, if appropriate
* bump [version information](https://github.com/ComputationalRadiationPhysics/mallocMC/blob/dev/src/include/mallocMC/version.hpp)
* check the years in the [license](https://github.com/ComputationalRadiationPhysics/mallocMC/blob/dev/LICENSE)
* If the API changed, check files like [README.md](https://github.com/ComputationalRadiationPhysics/mallocMC/blob/dev/README.md) and [Usage.md](https://github.com/ComputationalRadiationPhysics/mallocMC/blob/dev/Usage.md) to be up-to-date
* edit [changelog](https://github.com/ComputationalRadiationPhysics/mallocMC/blob/dev/CHANGELOG.md)
 - release date must match the current day
 - check if the referenced milestone is correct
 - check if the referenced compare-view is correct

### During the release
* merge all these changes to the `dev` branch
* merge the `dev` branch into `master` (Using another Pull-request?)
* draft a new release from the newly merged `master` branch
* write nice description, similar to the already existing ones
* do the release-dance
* hit the release-button

### After the release
* fetch the DOI from [Zenodo](https://zenodo.org/search?ln=en&p=mallocMC&action_search=) (should be auto-generated?)
* add the DOI to the release description