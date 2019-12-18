# How to Build

First, follow the instructions to install the [IVCT Framework](https://github.com/dis-ivct-org/IVCT_Framework) if it is not already done. Make sure the compiled files are present on the local m2 repository as this project is dependent on them.

gradlew clean  
gradlew build  
gradlew install

The same steps then need to be performed for the Model & Encoders project, available at https://github.com/MSG134/Models-Encoders

Make sure your gradle file points to the correct path for open-dis libraries in TS_MunitionDetonationIntegrityChecker/TS_DisMunitionDetonationIntegrityChecker/TS_DisMunitionDetonationIntegrityChecker.gradle and TS_MunitionDetonationIntegrityChecker/DisMunitionSut/DisMunitionSut.gradle :

compile files ("\\YOUR_PATH_HERE\\openDis\\open-dis_4.16.jar")
compile files ("\\YOUR_PATH_HERE\\openDis\\dis-enums_1.1.jar")


It is important to copy and paste some files to the IVCT\_Framework RuntimeConfig folder.
 - TS\_EntityIntegrityChecker/build/install/TS\_EntityIntegrityChecker/ folder needs to be copied into IVCT\_Framework\_RuntimeConfig/TestSuites/
 - if you modified any element in the EntityAgent/src/main/resources/ folder, copy them into RuntimeConfig/IVCTsut/EntityAgent/resources/

The badge and the SuT information should have been copied from the TestSuite to the IVCT_Framework'S RuntimeConfig.