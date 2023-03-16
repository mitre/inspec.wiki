The instruction contain here are applicable for generating `InSpec Profiles` from to Security Technical Implementation Guide (STIG)

1.	Download the STIG Document Library from [STIGs Document Library](https://public.cyber.mil/stigs/downloads/)
2.	Extract the contents into a working directory (.xsl, xccdf.xml, and other files)
3.	Use the SAF generate command to setup the environment (generate the skeleton)
    * Use the xccdf.xml file provided by the guidance previously downloaded

    ```bash
    saf generate xccdf_benchmark2inspec_stub -i [xccdf.xml file]  -o [output folder]
    ```

    The `saf generate ...` command creates a directory (provided by the -o option) that contains the following:

        * controls: directory containing all controls
        * libraries: directory – empty
        * inspect.yaml: file containing STIG updates and inputs

    *NOTE*: Use the -h for additional command line help. For example: `saf generate -h` or `saf generate xccdf_benchmark2inspec_stub -h`

4. Add any required scripts to the library directory
5. Update `inspect.yaml` with any and all necessary inputs
6. Create a [README](#readme-file) with a minimum of the sections provided in the skeleton below.
7. Create a [LICENSE](#license-file) file, use the content provided in the skeleton below.


## README File
### stig name
InSpec profile to validate the secure configuration of Kubernetes cluster against [DISA's](https://public.cyber.mil/stigs/) [STIG Name] Version [value] Release [value].

### Getting Started
Provide all of the necessary information required to run the InsPec Profile

### Requirements
Provide any requirements to conduct the security validation

## LICENSE File 
Licensed under the apache-2.0 license, except as noted below.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

Redistributions of source code must retain the above copyright/ digital rights legend, this list of conditions and the following Notice.

Redistributions in binary form must reproduce the above copyright copyright/digital rights legend, this list of conditions and the following Notice in the documentation and/or other materials provided with the distribution.

Neither the name of The MITRE Corporation nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

MITRE’s licensed products incorporate third-party materials that are subject to open source or free software licenses (“Open Source Materials”). The Open Source Materials are as follows:

DISA STIGs. Please visit [Security Technical Implementation Guides (STIGs)](https://public.cyber.mil/stigs/) for full terms of use.

The Open Source Materials are licensed under the terms of the applicable third-party licenses that accompany the Open Source Materials. MITRE’s license does not limit a licensee’s rights under the terms of the Open Source Materials license. MITRE’s license also does not grant licensee rights to the Open Source Materials that supersede the terms and conditions of the Open Source Materials license.

