Welcome to the Nexus2 wiki!

# Getting Started
1. [Install node.js](https://nodejs.org/en/download/) which comes with npm, a JS package manager. 
2. On terminal, run `npm` to check if node has been successfully installed
3. Once installed, navigate to repository directory (i.e. `C:/Users/[username]/Desktop/Nexus2`) and run `npm install`
4. After all packages have been installed, run application with `npm start`
5. Once server is successfully running, open on browser at `localhost:3000`

# Updating Apache Configuration on UCLA Server
1. VPN onto the UCLA network if you're off campus
2. ssh into the etkspace.scandinavian.ucla.edu space (email Daniel for access) 
3. go to root directory by `cd ../../` you should see `bin  boot  dev  etc  home  lib  lib64  lost+found  media  mnt  opt  proc  root  sbin  selinux  srv  sys  tmp  usr  var` directories
4. cd into `/etc/httpd/conf` and open httpd.conf for server configuration

# Updating Project on UCLA Server
1. VPN onto UCLA network if you're off campus
2. ssh into the etkspace.scandinavian.ucla.edu space (email Daniel for access)
3. On your project, `npm run build` this will compile the code down from React to normal/efficient JS
4. replace build folder in `/home/danielhuang/public_html/Nexus2/`
5. project should be served from here
