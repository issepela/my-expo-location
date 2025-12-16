This is a small variation of expo-location that gives the height above the ellipsoid WGS84 also on Android an on iOS

on swift - iOS the logic is:

    if #available(iOS 15.0, *) {
    
      altitudeValue =  location?.ellipsoidalAltitude
      
    } else {
    
      altitudeValue =  location?.altitude
      
    }


in jour package.json put

"expo-location": "github:issepela/my-expo-location#v19.0.7"


# ORIGINAL EXAPI documentation

Allows reading geolocation information from the device. Your app can poll for the current location or subscribe to location update events.

- [Documentation for the latest stable release](https://docs.expo.dev/versions/latest/sdk/location/)
- [Documentation for the main branch](https://docs.expo.dev/versions/unversioned/sdk/location/)
