# For Administrators

Simple Keyboard supports managed configurations: https://developer.android.com/work/managed-configurations

Configurable settings: https://github.com/rkkr/simple-keyboard/blob/master/app/src/main/res/xml/app_restrictions.xml

### Layouts configuration

`pref_enabled_subtypes` format: `{locale}:{layout};{locale}:{layout};...`. Example: `en_US:qwerty;en_US:qwertz;de:qwertz`.

Supported locales and layouts: https://github.com/wildwind123/simple-keyboard/blob/master/app/src/main/java/rkr/simplekeyboard/inputmethod/latin/utils/SubtypeLocaleUtils.java

Currently selected subtypes are logged in message: `Loading subtypes: en_US:qwerty;en_US:qwertz;de:qwertz`

# For Developers

- Setup Android 15 or older emulator
- Install https://github.com/googlesamples/android-testdpc and setup work profile
- In Android Studio _Run/Debug Configurations_ enable _Install for all users_
- Apply configurations using _Test DPC_