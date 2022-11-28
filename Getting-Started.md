## Prerequisites

The prerequisites for this extension are the same as the main NIST project. 

## Getting Started

Currently, this extension only adds an additional script to the scripts folder in the project. You can clone this repository in its entirety or simply add the mSCP_Exemption_generator.py script to your already existing scripts folder inside the macos_security folder.

`git clone https://github.com/cwbornl/macos_security.git`

`cd macos_security`

`pip3 install -r requirements.txt --user`

`bundle install --binstubs --path mscp_gems`

**As emphasized in the main project, it's important to work from one of the OS specific branches.**

### Generate a Baseline

1. Follow the directions for generating a baseline from the main macOS Security Page:
https://github.com/usnistgov/macos_security/wiki/Generate-a-Baseline
This will create the baseline file in the build->baselines folder
2. Follow the directions for generating guidance for your baseline: 
https://github.com/usnistgov/macos_security/wiki/Generate-Guidance

With a baseline and guidance created, you can now begin to create the exemptions.
