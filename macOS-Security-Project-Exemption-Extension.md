Welcome to the exception fork of the macOS security project. This addition to the NIST was born out from a need for more control over the exemption feature of the project.

## Exemptions in the Main Project

The security project has several ways to deal with modifications to the existing baselines it supports. The individual rules can be customized by copying the rules into the custom folder and making modifications to the resulting files. These can be set into manual mode which allows you to audit without enforcement. In addition, the generated baseline compliance script checks the status of the exempt flag for every rule and will take the exemption into account for auditing and enforcement. Refer to the main macOS security project wiki for full descriptions of how these features work.

## The Limitations

While the above features do provide for some customizations of your baseline, there are some limitations that make these only effective if the exemptions need to be applied globally across a set of machines. If individual machines require exemptions to rules that need to apply to others, it requires building a script to set exemption flags properly on the specific machines. With 150+ possible rules in a baseline, this can quickly become a complicated structure to maintain and create these scripts.

## The Config Profile Problem

Many of the rules in the security baselines are implemented through distributed configuration profiles rather than a command line argument. This means that setting the exempt flag will only affect the auditing results and cannot control the enforcement, which would typically be applied from an MDM through distributed config profiles. While most MDMs provide a means of scoping computers to these profiles through collections or groups of machines, an additional issue is presented with this solution. The project generates its configuration profiles by preference domain. These preference domains can have multiple settings and those settings can be defined in different rules. When these profiles are distributed, they can only be applied as a whole. There's no way of applying some of the settings to some machines but not others.

## The Solution

This extension to the macOS Security Project attempts to solve this problem by allowing administrators to define groups of rules into exemptions. It will then generate a new set of profiles and settings plists for the domains that contain conflicting config profile settings. A future build will also generate an exemption script for further automation that will be designed to work with Jamf alongside the compliance script generated from the main project to set the exemption keys for the exemption(s) the machines.