We have a number of Git repositories and branches that we are using for development.

## Repositories

The following are public repositories that can be accessed without authorization:

- https://github.com/contiki-os/contiki - Official upstream Contiki repository
- https://github.com/eistec/contiki - Eistec official public Contiki repository
- https://github.com/eistec/mulle - Eistec official public repository for small tools and configuration files for the Mulle. This is mostly useful for starting new ports or projects without Contiki. This is also the repo that contains the tool for flashing the programmer board serial number (only needs to be done once, we do it before we deliver any programming boards to users).
- https://github.com/gebart/contiki - Personal development repository for Joakim Gebart's public Contiki code. Branches in this repo will be rebased and/or deleted on a regular basis, do not use this as a starting point for anything unless I tell you to get a specific file or patch from it because you will have problems if you try to merge with anything else..

There are a number of private repositories for application development used within different projects. Ask the project leader of each project for more information.

Below is a summary of some key branches on the repositories.

### Branches on eistec/contiki


#### `master`
Mirror of contiki-os/contiki master branch, without any modifications, the upcoming Contiki-3.x.

#### `release-2-7`
Mirror of contiki-os/contiki release-2-7 branch, the official Contiki-2.7, without any modifications.

#### `mulle-2-7`
Contiki 2.7 with the K60 CPU and Mulle platform added. This is basically working and used by Arrowhead T1.8 Generation 1 demo. Avoid using this for new projects, we have not backported all new drivers and fixes that we are doing on the Contiki-3.x port.

#### `mulle-master`
Current development version of Contiki-3.x with K60 CPU and Mulle platform added. This is used by Arrowhead T1.8 Generation 2 demo. Use this for new development.

#### `mulle-master-upstream`
This is what we are trying to get merged into Contiki upstream in order to make the Mulle an official platform of Contiki. See the pull request at https://github.com/contiki-os/contiki/pull/776. Do not use this as a base for any application development, this branch will be rebased and squashed and otherwise messed up during the pull request lifetime.
