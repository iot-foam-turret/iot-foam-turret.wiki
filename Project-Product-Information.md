## Team Name
* Pi in the Face: Builder Turret, Codename Eye-o-T
## Headline
* Fully automated Foam Turret that can identify and target a player with an easy to use companion app
## Tweet-sized Description
* The Builder Turret is a fully automated raspberry pi controlled IoT foam turret. With the companion app you can view and change the turrets target, and if you want, take control of the turret to manually aim and shoot.
## Paragraphs on team's Why, What, Wow
* Why
  * Our team set out to build an IoT Hackathon project that would be challenging, exciting, and most importantly fun for the whole team.
* What
  * Using our previous skills of working with cloud technologies and a little experience with electronics, we built a fully automated, remote controllable, foam(nerf) turret. 
  * We started with the hardware. Nothing would succeed if the hardware wasn’t up to par. We configured our raspberry pi and assembled the necessary hardware to connect and control the turret and blaster. 
  * While working on the hardware, we utilized GitHub to organize our entire project with source code repositories, wiki pages, and a project Kanban board.
  * Once we had the turret operational, we next moved on to connecting and communicating to AWS IoT Core. 
  * Once connected we stood up our companion app and connected our users through AWS IoT to the turret itself. We started with the remote control and once that was successful, we moved to uploading images of our target and allowing the turret to utilize those images when deciding if it should act. 
  * To decide when to move and fire, we utilized local computer vision to detect motion, find faces in the view, and track them. Once we have a face, we send that to AWS Rekognition to compare against our image uploaded from the app to make the ultimate decision.
* Wow
  * Have you seen the nerf turret?
  * Brought our Software Engineering skills and extended them to ambitious hardware goals resulting is a fully functional foam turret.
  * Explored capabilities of Computer Vision on a Raspberry Pi.
  * Mobile first companion web app utilizing React with AWS Amplify.
  * Explored and Implemented AWS IoT Core to connect our Turret to users of the companion app.

## Partner offerings utilized
* AWS IoT Core - Turret state synced to the cloud
* AWS Rekognition - Compare faces
* AWS Amplify - Initialize backend infrastructure and connect app.
* Core AWS services - S3, Cloudfront, Cognito, SNS.
