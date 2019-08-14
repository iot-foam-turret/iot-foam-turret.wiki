Project Names:
- IoT Foam Turret
- Eye-o-T  (Eye out Turret?)
- Pi In The Face

Research:
- AWS Greengrass
- Face Recognition

Device:
- Runner script/app
- Turret Module
    - Rotate device
    - Shoot
- Services?
    - Camera(s)
        - Motion detection
        - Face tracking?
- AWS IoT
    - Sync with Shadow
    - Stream Camera(s)? (CameraConnector)
    - AWS Greengrass?

AWS IoT:
- Device Shadow
    - Track stats? (Ammo, batter, targets, etc.)
    - Patrol - Tracking - Firing - Sleeping
    - Position (Pitch & Yaw/X & Y)
- CameraConnector?
- SNS Subscriptions to update users?

SPA/PWA/App
- React & Amplify
- Login
- GraphQL (or Rest) custom lambda to talk to AWS IoT
- View status from shadow
- View camera feed?
- Control remotely?
    - Patrol/Sleep
    - Move to X/Y (and shoot?)
    - Fire on command
- Upload/Take photo of target for face detection
