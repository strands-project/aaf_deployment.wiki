__This is a public Wiki, no confidential information to go in here!__

# AAF Deployment 2015

A number of pages on [strands_management](https://github.com/strands-project/strands_management) (restricted access) describe the AAF scenario in greater detail:
* [General Scenario description](https://github.com/strands-project/strands_management/wiki/Y2-Integration---Care-Scenarios)
  * Bellbot (lead by Yiannis)
  * Walking Group (lead by Christian D)
  * Info Terminal (lead by Michi)
* [Setup Network etc. at AAF](https://github.com/strands-project/strands_management/wiki/Y2-Integration-Scenarios)
* [General task and Deliverables for yr2](https://github.com/strands-project/strands_management/wiki/Y2-Tasks)
* [Overview of STRANDS packaging and releasing procedures](https://github.com/strands-project/strands_management/wiki/STRANDS-software-packaging,-deployment,-and-testing-(using-Jenkins))

## General structure

* The deployment shall be based on released packages on indigo amd64
* This [aaf_deployment](https://github.com/strands-project/aaf_deployment) repository is meant solely for *AAF-specific packages*, anything that has a wider use outside the AAF deployment shall go in dedicated packages, e.g. in [strands_apps](https://github.com/strands-project/strands_apps).
* Contributions are via pull requests only and rigorous code review will take place, in particular after the feature freeze milestone.

## Milestones
1. [AAF 2015 Feature Freeze](https://github.com/strands-project/aaf_deployment/milestones/aaf_2015_feature_freeze) __2/4/15__:
2. [AAF 2015 Pre-Deployment](https://github.com/strands-project/aaf_deployment/milestones/aaf_2015_pre_deployment)
3. [AAF 2015 Deployment](https://github.com/strands-project/aaf_deployment/milestones/aaf_2015_deployment)