# To install locally
1. install node 10.15 or greater
2. clone this repo
3. run `npm install` in the root directory
4. run `npm start` to run the server

# To update the production server
1. sign into the Droplet
2. `cd ~/capstone497api`
3. `git pull origin master` (if you installed a new node package in the project, run `npm install` before restarting)
4. `pm2 restart 0 && pm2 logs 0`

# To deploy to a different server
1. install node
2. install pm2 `npm install -g pm2`
3. clone the repo
4. `npm install` inside the repo directory
5. run `pm2 start index.js`
6. run `pm2 monit` to check that the server is running

`pm2` is the daemon we rely on to start and run the app, as well as restart it if it crashes, or restart it if the droplet needs to be restarted.