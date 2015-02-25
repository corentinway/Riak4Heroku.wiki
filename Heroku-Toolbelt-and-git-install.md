Clone this git repository

```
$ git clone https://github.com/corentinway/Riak4Heroku.git
Cloning into 'Riak4Heroku'...
remote: Counting objects: 224, done.
remote: Compressing objects: 100% (96/96), done.
remote: Total 224 (delta 115), reused 219 (delta 110), pack-reused 0
Receiving objects: 100% (224/224), 41.76 KiB | 0 bytes/s, done.
Resolving deltas: 100% (115/115), done.
Checking connectivity... done.

$ cd Riak4Heroku
```

Create an Heroku application

```
$ heroku create riak-deployed2
Creating riak-deployed2... done, stack is cedar-14
https://riak-deployed2.herokuapp.com/ | https://git.heroku.com/riak-deployed2.git
```

The heroku git repository was created: <code>https://git.heroku.com/riak-deployed2.git</code>.

Add the heroku git repository as a remote repository

```
$ git remote add heroku https://git.heroku.com/riak-deployed2.git
$ git remote -v
heroku  https://git.heroku.com/riak-deployed2.git (fetch)
heroku  https://git.heroku.com/riak-deployed2.git (push)
origin  https://github.com/corentinway/Riak4Heroku.git (fetch)
origin  https://github.com/corentinway/Riak4Heroku.git (push)
```

Set the multi buildpack.

```
$ heroku config:set BUILDPACK_URL=https://github.com/d
dollar/heroku-buildpack-multi
Setting config vars and restarting riak-deployed2... done, v3
BUILDPACK_URL: https://github.com/ddollar/heroku-buildpack-multi
```


Then deploy on heroku

```
$ git push heroku master
Counting objects: 224, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (91/91), done.
Writing objects: 100% (224/224), 41.76 KiB | 0 bytes/s, done.
Total 224 (delta 115), reused 224 (delta 115)
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> Fetching custom git buildpack... done
remote: -----> Multipack app detected
remote: =====> Downloading Buildpack: https://github.com/corentinway/heroku-buildpack-apt
remote: =====> Detected Framework: Apt
remote: -----> Updating apt caches
remote:        Ign http://archive.ubuntu.com trusty InRelease
remote:        Ign http://archive.ubuntu.com trusty-security InRelease
remote:        Ign http://archive.ubuntu.com trusty-updates InRelease
remote:        Get:1 http://archive.ubuntu.com trusty Release.gpg [933 B]
remote:        Get:2 http://archive.ubuntu.com trusty-security Release.gpg [933 B]
remote:        Get:3 http://archive.ubuntu.com trusty-updates Release.gpg [933 B]
remote:        Get:4 http://archive.ubuntu.com trusty Release [58.5 kB]
remote:        Get:5 http://archive.ubuntu.com trusty-security Release [62.0 kB]
remote:        Get:6 http://archive.ubuntu.com trusty-updates Release [62.0 kB]
remote:        Get:7 http://archive.ubuntu.com trusty/main amd64 Packages [1,350 kB]
remote:        Get:8 http://archive.ubuntu.com trusty/universe amd64 Packages [5,859 kB]
remote:        Get:9 http://archive.ubuntu.com trusty/main Translation-en [762 kB]
remote:        Get:10 http://archive.ubuntu.com trusty/universe Translation-en [4,089 kB]
remote:        Get:11 http://archive.ubuntu.com trusty-security/main amd64 Packages [220 kB]
remote:        Get:12 http://archive.ubuntu.com trusty-security/main Translation-en [113 kB]
remote:        Get:13 http://archive.ubuntu.com trusty-updates/main amd64 Packages [446 kB]
remote:        Get:14 http://archive.ubuntu.com trusty-updates/main Translation-en [213 kB]
remote:        Ign http://archive.ubuntu.com trusty/main Translation-en_US
remote:        Ign http://archive.ubuntu.com trusty/universe Translation-en_US
remote:        Fetched 13.2 MB in 8s (1,586 kB/s)
remote:        Reading package lists...
remote: -----> Fetching .debs for libpam0g-dev
remote:        Reading package lists...
remote:        Building dependency tree...
remote:        The following NEW packages will be installed:
remote:          libpam0g-dev
remote:        0 upgraded, 1 newly installed, 0 to remove and 102 not upgraded.
remote:        Need to get 109 kB of archives.
remote:        After this operation, 387 kB of additional disk space will be used.
remote:        Get:1 http://archive.ubuntu.com/ubuntu/ trusty/main libpam0g-dev amd64 1.1.8-1ubuntu2 [109 kB]
remote:        Fetched 109 kB in 0s (668 kB/s)
remote:        Download complete and in download only mode
remote: -----> Fetching .debs for libssl0.9.8
remote:        Reading package lists...
remote:        Building dependency tree...
remote:        The following NEW packages will be installed:
remote:          libssl0.9.8
remote:        0 upgraded, 1 newly installed, 0 to remove and 102 not upgraded.
remote:        Need to get 861 kB of archives.
remote:        After this operation, 2,391 kB of additional disk space will be used.
remote:        Get:1 http://archive.ubuntu.com/ubuntu/ trusty/universe libssl0.9.8 amd64 0.9.8o-7ubuntu3.1 [861 kB]
remote:        Fetched 861 kB in 0s (4,952 kB/s)
remote:        Download complete and in download only mode
remote: -----> Installing libpam0g-dev_1.1.8-1ubuntu2_amd64.deb
remote: -----> Installing libssl0.9.8_0.9.8o-7ubuntu3.1_amd64.deb
remote: -----> Writing profile script
remote: =====> Downloading Buildpack: https://github.com/corentinway/heroku-buildpack-dpkg
remote: =====> Detected Framework: Dpkg
remote: -----> Fetching http://s3.amazonaws.com/downloads.basho.com/riak/2.0/2.0.4/ubuntu/trusty/riak_2.0.4-1_amd64.deb
remote:   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
remote:                                  Dload  Upload   Total   Spent    Left  Speed
remote: 100 52.8M  100 52.8M    0     0  77.8M      0 --:--:-- --:--:-- --:--:-- 77.8M
remote: -----> Installing riak_2.0.4-1_amd64.deb
remote: -----> Writing profile script
remote: =====> Downloading Buildpack: https://github.com/heroku/heroku-buildpack-nodejs
remote: =====> Detected Framework: Node.js
remote:
remote: -----> Reading application state
remote:        package.json...
remote:        build directory...
remote:        cache directory...
remote:        environment variables...
remote:
remote:        Node engine:         unspecified
remote:        Npm engine:          unspecified
remote:        Start mechanism:     Procfile
remote:        node_modules source: package.json
remote:        node_modules cached: false
remote:
remote:        NPM_CONFIG_PRODUCTION=true
remote:        NODE_MODULES_CACHE=true
remote:
remote: -----> Installing binaries
remote:        Resolving node version (latest stable) via semver.io...
remote:        Downloading and installing node 0.12.0...
remote:        Using default npm version: 2.5.1
remote:
remote: -----> Building dependencies
remote:        No cache available
remote:        Installing node modules
remote:        npm WARN package.json Riak4Heroku@1.0.0 No repository field.
remote:
remote:        > Riak4Heroku@1.0.0 postinstall /tmp/build_7925c8051fca1842c6d0aac0eb7dda75
remote:        > chmod +x .profile.d/* ; chmod +x * ; ./setup_riak.sh
remote:
remote:        Riak post install
remote:          - backup files
remote:          - deploy new files
remote:
remote: -----> Checking startup method
remote:        Found Procfile
remote:
remote: -----> Finalizing build
remote:        Creating runtime environment
remote:        Exporting binary paths
remote:        Cleaning npm artifacts
remote:        Cleaning previous cache
remote:        Caching results for future builds
remote:
remote: -----> Build succeeded!
remote:
remote:        Riak4Heroku@1.0.0 /tmp/build_7925c8051fca1842c6d0aac0eb7dda75
remote:        └── (empty)
remote:
remote:        WARNING: Node version not specified in package.json
remote:        https://devcenter.heroku.com/articles/nodejs-support#specifying-a-node-js-version
remote:
remote: Using release configuration from last framework (Node.js).
remote: -----> Discovering process types
remote:        Procfile declares types -> web
remote:
remote: -----> Compressing... done, 68.1MB
remote: -----> Launching... done, v4
remote:        https://riak-deployed2.herokuapp.com/ deployed to Heroku
remote:
remote: Verifying deploy... done.

Warning: Your console font probably doesn't support Unicode. If you experience strange characters in the output, conside
r switching to a TrueType font such as Lucida Console!
To https://git.heroku.com/riak-deployed2.git
 * [new branch]      master -> master
```

Now, you can open your application.

```
$ heroku open
```


