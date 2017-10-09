Notes on how to deploy:

[[1] Beginner guide to Installing Meteor 1.4 on AWS EC2](https://stackoverflow.com/documentation/meteor/4773/beginner-guide-to-installing-meteor-1-4-on-aws-ec2#t=201708290239106152769)

[[2] Deploying a Meteor App with AWS Elastic Beanstalk](https://themeteorchef.com/tutorials/how-to-deploy-a-meteor-application-to-aws-elastic-beanstalk)

SSH into Elastic Beanstalk instance with `eb ssh`

Steps to update the current version: 
1) Build the new version
```
$ npm install --production
$ meteor build --directory ../build_tmp/ --architecture os.linux.x86_64
```

2) Remove old build files 
```
$ cd ../build/bundle
$ rm README
$ rm main.js
$ rm -rf programs
$ rm -rf server
$ rm package.json
$ rm star.json
```
3) Copy new build files
4) Deploy with `eb deploy`