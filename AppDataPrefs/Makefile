ARCHS = arm64 arm64e
TARGET = iphone:clang:16.5:15.0
THEOS_PACKAGE_SCHEME ?= roothide

include $(THEOS)/makefiles/common.mk

BUNDLE_NAME = AppDataPrefs

AppDataPrefs_FILES = ADPreferencesController.m \
	Classes/ADPrefsHelper.m \
	Classes/Cells/ADHeaderTableViewCell.m \
	Classes/Cells/ADSwitchTableViewCell.m \
	Classes/Controllers/ADSelectListTableViewController.m \
	../AppData/Classes/Helpers/ADSettings.m
AppDataPrefs_CFLAGS = -fobjc-arc -Wno-deprecated-declarations -Wno-error \
	-I. -IClasses -IClasses/Cells -IClasses/Controllers -I../AppData/Classes/Helpers
AppDataPrefs_FRAMEWORKS = UIKit Foundation
AppDataPrefs_PRIVATE_FRAMEWORKS = Preferences
AppDataPrefs_INSTALL_PATH = /Library/PreferenceBundles

include $(THEOS_MAKE_PATH)/bundle.mk

internal-stage::
	$(ECHO_NOTHING)mkdir -p $(THEOS_STAGING_DIR)/Library/PreferenceLoader/Preferences$(ECHO_END)
	$(ECHO_NOTHING)cp entry.plist $(THEOS_STAGING_DIR)/Library/PreferenceLoader/Preferences/AppDataPrefs.plist$(ECHO_END)
	$(ECHO_NOTHING)cp Resources/AppData@2x.png Resources/AppData@3x.png $(THEOS_STAGING_DIR)/Library/PreferenceLoader/Preferences/$(ECHO_END)
