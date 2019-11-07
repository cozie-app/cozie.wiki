For Versa 2

```json
{
  "fitbit": {
    "appType": "clockface",
    "appDisplayName": "cozie",
    "iconFile": "resources/icon.png",
    "wipeColor": "",
    "requestedPermissions": [
      "access_heart_rate",
      "access_location",
      "access_internet",
      "run_background",
      "access_activity",
      "access_user_profile"
    ],
    "buildTargets": [
      "higgs",
      "meson",
      "gemini",
      "mira"
    ],
    "i18n": {
      "en": {
        "name": "cozie"
      }
    },
    "defaultLanguage": "en-US",
    "appUUID": "512ce6c5-f633-4f7b-853c-891869f5e3d8"
  },
  "devDependencies": {
    "@fitbit/sdk": "~4.0.0",
    "@fitbit/sdk-cli": "^1.7.0"
  },
  "dependencies": {
    "@fitbit/sdk": "~4.0.0",
    "@fitbit/sdk-cli": "^1.7.0"
  },
  "scripts": {
    "build": "fitbit-build"
  }
}

```

For using fitbit emulator as of 7 Novemember 2019
```json

{
  "fitbit": {
    "appType": "clockface",
    "appDisplayName": "coolbit",
    "iconFile": "resources/icon.png",
    "wipeColor": "",
    "requestedPermissions": [
      "access_heart_rate",
      "access_location",
      "access_internet",
      "run_background",
      "access_activity",
      "access_user_profile"
    ],
    "buildTargets": [
      "higgs",
      "meson",
      "gemini"
    ],
    "i18n": {
      "en": {
        "name": "coolbit"
      }
    },
    "defaultLanguage": "en-US",
    "appUUID": "d787c911-ce11-432e-8b68-69da0f3446c8"
  },
  "devDependencies": {
    "@fitbit/sdk": "~3.1.0"
  },
  "dependencies": {
    "@fitbit/sdk-cli": "~1.6.0"
  },
  "scripts": {
    "build": "fitbit-build"
  }
}

````
