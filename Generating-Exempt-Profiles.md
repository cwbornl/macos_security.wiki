From the main menu, select option 3 (Factor configuration preference conflicts). The script will then compare the rules added to any exemptions that have been defined with all of the rules in the baseline and display a list of any conflicts. The user will then be asked if they want to create new exempted config profiles. Select (y) to continue.

### Generated profiles

The script will create 2 sets of new profiles:

+ ./build/{baseline}/exemptions/exempt_configs/mobileconfigs
+ ./build/{baseline}/exemptions/nonexempt_configs/mobileconfigs

The exempt folder will contain new profiles (a set of mobile configs and plists) for any domain with a conflict in the baseline. These files will be prefaced with the exemption id followed by the domain.

The nonexempt folder will contain new profiles (a set of mobile configs and plists) for any domain without a conflict. Any settings in that domain that conflict will be removed as they are represented in one of the exempt configs.
