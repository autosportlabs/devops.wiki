Jenkins is a decrepit dinosaur and Mother Nature just needs to get on with the extinction thing already.  Every [release](http://jenkins-ci.org/changelog) fixes two bugs it introduced in the last build and adds three more.  It is CI-hostile in just about every way imaginable.  Upgrade at your own risk.

Initial installation is done with Puppet.  The main Jenkins version is pinned via hiera, but plugins are not.  

## Required plugins

* [Github Authentication plugin](http://wiki.jenkins-ci.org/display/JENKINS/Github+OAuth+Plugin)

## Security

1. … → Configure Global Security
2. check "Enable security"
3. Access Control, Security Realm: Github Authentication Plugin
4. Access Control, Authorization: Github Commiter Authorization Strategy

Crap, I don't have access to the autosportlabs organization on github to manage authorization.