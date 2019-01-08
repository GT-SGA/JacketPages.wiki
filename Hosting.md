JacketPages is currently hosted as two separate apps, a static React frontend on AWS S3 and a node.js backend on AWS Elastic Beanstalk using an Amazon Linux instance.

### Frontend
To get the static files that can be hosted on S3, cd into the client folder and run `npm run build`. This creates a build folder with all of the files needed for the frontend to run. To host it, follow S3 instructions for setting up a bucket to host a website then upload the contents of the build folder to the S3 bucket.

### Backend
The backend has a lot of moving parts and is kind of tricky to get running. There is probably a more elegant way to do this, but I created an Elastic Beanstalk application for a node.js environment, then used the cli to create an environment.
##### 1. Set up Elastic Beanstalk
Don't worry about connecting it to GitHub or whatever because you need to ssh into it anyway to start the redis server and for mysql. I pretty much just followed this article https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html.
##### 2. SSH into EC2 instance
You may need to run `eb init --interactive` from inside the JacketPages folder to create a new key pair to allow you to ssh. I set the key pair thing up incorrectly and ssh was hopelessly broken so I had to make a new Elastic Beanstalk application which worked if it comes to that.
##### 3. Setup the instance
After you ssh into the EC2 instance, clone the GitHub repo and cd into the folder.
* Install redis-cli:
```
sudo yum install gcc
wget http://download.redis.io/redis-stable.tar.gz && tar xvzf redis-stable.tar.gz && cd redis-stable && make
cd deps
make hiredis jemalloc linenoise lua geohash-int
cd ..
make install
```
If an error like 'permission denied' happens, just use sudo. If any errors about needing dependencies happen, just use `sudo yum install` with whatever is missing.
