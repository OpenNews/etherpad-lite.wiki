## Quick background on how OpenNews etherpad works

**Overview:** We run an `etherpad-lite` instance on Heroku, which is publicly available at https://etherpad.opennews.org. The instance uses a Postgres db and a Standard 1X dyno (512MB RAM, 1x CPU share). In testing via `etherpad-load-test`, these resources are more than enough to handle our normal traffic.

**Deployment details:** We use SSL for our etherpad-lite instance, which means that to run on Heroku, we need [our own forked version of `etherpad-lite`](https://github.com/OpenNews/etherpad-lite) that includes [`heroku-ssl-redirect`](https://github.com/nodenica/node-heroku-ssl-redirect). That means we also use [a forked version of `etherpad-lite-heroku`](https://github.com/OpenNews/etherpad-lite-heroku), which pulls in our version of the etherpad software as a submodule.

The `etherpad-lite-heroku` wrapper is what actually gets deployed to Heroku, where it runs [a launch script](https://github.com/OpenNews/etherpad-lite-heroku/blob/master/preparse.rb) that does some config and starts the etherpad service.

### Release commits

**v1.8.6**

etherpad-lite https://github.com/OpenNews/etherpad-lite/commit/1039ba6d8cc9097b2063c9b40a29b380b5a83850  

etherpad-lite-heroku https://github.com/OpenNews/etherpad-lite-heroku/commit/9cba67e0a09d49117f6639f39c78c29740b5b915  


**v1.8.0**

etherpad-lite https://github.com/OpenNews/etherpad-lite/commit/df18194a9394386061ecc9ec14da8b42a3177226  

etherpad-lite-heroku https://github.com/OpenNews/etherpad-lite-heroku/commit/ee901df8b81da946a5d2567f8dc7a1cc55e8d371  


