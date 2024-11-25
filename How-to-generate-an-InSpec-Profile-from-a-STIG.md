---
> [!CAUTION]
># The latest process for generating InsPec profiles is documented in [How to generate InSpec Profile Structures](https://github.com/mitre/saf/wiki/How-to-generate-InSpec-Profile-Structures)
---

The instructions contained here are applicable for generating the base of an InSpec profile from a DISA Security Technical Implementation Guide (STIG) expressed in XCCDF XML format. STIGs in XCCDF XML format are available for download from [DISA's public website](https://public.cyber.mil/stigs/).

1.	Download the STIG files for the component for which you are making a profile from DISA's [STIG Document Library](https://public.cyber.mil/stigs/downloads/)
2.	Extract the contents into a working directory (.xsl, xccdf.xml, and other files)
3.	Use the `saf generate` command to setup the environment (generate the skeleton)
    * Use the xccdf.xml file provided by the guidance previously downloaded

    ```bash
    saf generate xccdf_benchmark2inspec_stub -i [xccdf.xml file]  -o [output folder]
    ```

    The `saf generate ...` command creates a profile directory (the path to which can be set by the -o flag) that contains the following:

        * `controls`: directory containing a `.rb` file for each control in the STIG
        * `libraries`: directory – empty, but can be populated with [custom resources](https://docs.chef.io/inspec/dsl_resource/) for the profile if necessary
        * `inspec.yaml`: file containing STIG updates and inputs

    *NOTE*: Use the -h flag for additional command line help. For example: `saf generate -h` or `saf generate xccdf_benchmark2inspec_stub -h`

4. Add any required scripts to the library directory
5. Update `inspec.yaml` with any and all necessary [inputs](https://docs.chef.io/inspec/profiles/#inspecyml)
6. Create a [README](#readme-file) with a minimum of the sections provided in the skeleton below.
7. Create a [LICENSE](#license-file) file using the content provided in the skeleton below.

## inspec.yaml
Edit the `inspec.yaml` file to identify the SAF team as the author/maintainer.
``` yaml
name: <profile name>
title: InSpec profile for testing <component> against <baseline>, <baseline version>.
maintainer: MITRE SAF Team
copyright: MITRE, 2022
copyright_email: saf@groups.mitre.org
license: Apache-2.0
summary: InSpec profile for testing <component> against <baseline>, <baseline version>.
description: InSpec profile for testing <component> against <baseline>, <baseline version>.
version: 1.1.0 # see note
inspec_version: ">= 4.0"
```
### version
For STIGs, this value should be set to match the version and release of the STIG, with the patch section of the semver reserved for releases of the profile itself. For example, if the profile is written to test against a STIG at version 2, release 3, the `version` field should be set to `2.3.1`, where X is the release of the profile itself.

## README File
### STIG name
InSpec profile to validate the secure configuration of <component name> against [DISA's](https://public.cyber.mil/stigs/) [STIG Name] Version [value] Release [value].

### Requirements
Provide any requirements to conduct the security validation:
* Required packages that must be installed on the runner system (for example, the PSQL client needs to be installed for InSpec to connect to a Postgres database for a scan)
* Link to installation instructions for InSpec itself

### Getting Started
Provide all of the necessary information required to run the InsPec Profile. This information will differ depending on the profile, but will usually include: 
* Descriptions of required inputs in `inspec.yaml`
* The terminal commands for running the InSpec profile against a target system with `inspec exec`
* Mention that InSpec JSON output is in the OASIS Heimdall Data Format (OHDF) and can be loaded into the Hiemdall application for easy analysis

See the [MITRE Red Hat Enterprise Linux Baseline 7 InSpec Profile](https://github.com/mitre/redhat-enterprise-linux-7-stig-baseline) for a good example.

## LICENSE and NOTICE Files 

Create a file named `LICENSE` at the root of the profile repo that contains the following text.
---

Licensed under the apache-2.0 license, except as noted below.  

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright/ digital rights legend, this list of conditions and the following Notice.

* Redistributions in binary form must reproduce the above copyright copyright/ digital rights legend, this list of conditions and the following Notice in the documentation and/or other materials provided with the distribution.

* Neither the name of The MITRE Corporation nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

---

Next, create a file named `NOTICE` at the root of the profile repo and add the following text.
---

© 2022 The MITRE Corporation.
 
Approved for Public Release; Distribution Unlimited. Case Number 18-3678.
 
NOTICE
 
MITRE grants permission to reproduce, distribute, modify, and otherwise use this software to the extent permitted by the licensed terms provided in the LICENSE.md file included with this project.
 
This software was produced by The MITRE Corporation for the U. S. Government under contract. As such the U.S. Government has certain use and data rights in this software. No use other than those granted to the U. S. Government, or to those acting on behalf of the U. S. Government, under these contract arrangements is authorized without the express written permission of The MITRE Corporation.
 
For further information, please contact The MITRE Corporation, Contracts Management Office, 7515 Colshire Drive, McLean, VA 22102-7539, (703) 983-6000.

DISA STIGs are published by DISA IASE, see: https://iase.disa.mil/Pages/privacy_policy.aspx

