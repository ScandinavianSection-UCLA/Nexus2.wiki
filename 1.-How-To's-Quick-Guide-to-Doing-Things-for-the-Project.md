Welcome to the Nexus2 wiki!

# Getting Started
1. [Install node.js](https://nodejs.org/en/download/) which comes with npm, a JS package manager. 
2. On terminal, run `npm` to check if node has been successfully installed
3. Once installed, navigate to repository directory (i.e. `C:/Users/[username]/Desktop/Nexus2`) and run `npm install`
4. After all packages have been installed, run application with `npm start`
5. Once server is successfully running, open on browser at `localhost:3000`

# Updating Apache Configuration on UCLA Server
1. VPN onto the UCLA network if you're off campus
2. ssh into the `etkspace.scandinavian.ucla.edu` space (email Daniel for access) 
3. go to root directory by `cd ../../` you should see `bin  boot  dev  etc  home  lib  lib64  lost+found  media  mnt  opt  proc  root  sbin  selinux  srv  sys  tmp  usr  var` directories
4. cd into `/etc/httpd/conf` and open httpd.conf for server configuration

# Updating Project on UCLA Server
1. VPN onto UCLA network if you're off campus
2. Create the production build locally by running: `npm react-scripts build` This will create minified project files to optimize runtime.  
3. ssh into the etkspace.scandinavian.ucla.edu space (email Daniel for access)
4. In `public_html/Nexus2` directory, use `git pull origin master`
5. Enter `npm install` 
6. After a couple of hours, the recent project should be served from here
