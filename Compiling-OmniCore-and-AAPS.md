These instructions are to compile development branch of OmniCore Android application on Windows Visual Studio (instructions have been tested and authored using Visual Studio Community Edition as an example, other version should work with slight variations).

The example below has been compiled and tried by several people using Android API 28 (Android 9.0 - Pie)

**Compile OmniCore using Visual Studio**
1. Download Visual Studio community 2019
1. Run it and select to install ‘Mobile Development with .NET’ workload - this is the only workload required
1. Select to open from github https://github.com/winemug/OmniCore/tree/dev
1. Tools/Android/SDK Manager – under Android 9.0 select ‘Android SDK Platform 28’ – apply changes – wait for that to install
1. Update platform tools to 28.0.2 and Build tools to 28.0.3
1. Under Solution Explorer tab on bottom right - double click OmniCore.sln
1. CTRL+ Shift + B to build
1. After successful compilation, right-click Solution OmniCore.sln and select Archive All
1. Archive Manager will open - click on Distribute button and select Ad hoc
1. Create Android keystore: set alias, password, name
1. Select certificate, then Save as to save signed apk to desired folder
1. Transfer apk to phone

**Compile AAPS for OmniCore**
1. Separately, fire up Android Studio, and change to omnicore_dev branch of https://github.com/winemug/AndroidAPS/tree/omnicore_dev
1. Build AAPS omnicore_dev branch to APK (following standard AAPS instructions except using winmug AAPS dev branch as in previous step)
1. Save settings in your current (omnipy) AAPS
1. Transfer AAPS (for omnicore) APK to phone and install

**How to run your newly compiled OmniCore and AAPS**
Once you have successfully transferred OmniCore and AAPS apks outlined in previous steps, please use the following sequence to verify correct installation of both components:

1.  If curently using omnipy or other AAPS change settings on AAPS first to  Open Loop and Virtual Pump

2.  export AAPS settings and transfer to PC.
3. uninstall currently installed AAPS
4. Install Omnicore 1st
5. then install AAPS, with import settings during the wizard.
6.  it will ask you to reboot application.
7. enjoy!
