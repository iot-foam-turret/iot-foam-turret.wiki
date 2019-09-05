Foam Turret App:

Pages:
- Login (Cognito)
- Admin
    - View/Edit Wanted Poster (Upload pictures)
    - Remote Control (Limit to one user at a time?)
- All Users
    - View Recorded Events


Pi-Turret “BOLO Tracker”:
- AWS IoT Core
    - Instilled on pi with certs
    - Modes:
        - Manual:
            - Subscribe to commands to control movement and firing
        - “FaceID”
            - Detect motion and send screens to Rekognition
    - Report back position and approximate ammo left

AWS
- IoT Setup for Pi-Turret
    - IoT event when out of ammo - SNS?
    - IoT event when face detected- SNS?
- S3 Bucket for BOLOs

