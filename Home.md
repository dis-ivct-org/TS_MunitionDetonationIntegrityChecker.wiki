# Package Contents
The different folders contained in this project refer to different capabilities and features. Refer to this section for a description of each.

## MunitionDetonationAgent
Contains the SiSuT project. The list of munition detonations to be published comes from .csv files refered in src/main/resources/config/config.properties. Since this interaction type contains an array of ArticulatedParameterStruct objects, the column responsible for holding this array rather holds a simple filename.  The file refered in this column holds the list of ArticulatedParameterStruct objects to be held in this MunitionDetonation.

This project contains dependencies to the models-encoders project.

## RuntimeConfig
The folder RuntimeConfig contains the required configuration to run the testcase using the IVCT test runner. "Installing" the capabilities of this TestSuite is done by compiling and building the project and copying the resulting compiled files to the IVCT_Framework RuntimeConfig folder. The copied tests then become available for startup through the TestEngine when the proper configuration files (as .json) are also copied to the RuntimeConfig.
More information on this subject can be found in the wiki (https://github.com/dis-ivct-org/IVCT_Runtime/wiki)

## TS_MunitionDetonationIntegrityChecker
This project contains the main testing logic. This project contains dependencies to the models-encoders and dis-ivct-framework projects.