Roxy is meant to work across multiple versions of MarkLogic. 

- MarkLogic 9: in progress. There may be MarkLogic features that are not yet fully supported. If you find one, please report it. 
- MarkLogic 8: actively tested and used. Report bugs if you find them. 
- MarkLogic 7: actively tested and used. Report bugs if you find them. 

Older versions of MarkLogic are no longer supported. This means that bugs specific to versions older than MarkLogic 7 are unlikely to be addressed and that new features may be introduced that break compatibility with old versions. 

Your properties will need to specify which version of MarkLogic you are using. Set the "server-version" property accordingly, typically in deploy/build.properties. 

    server-version=8

_Note: "Supported" means that people who work on Roxy will try to address problems that found as they have time to do so. We cannot commit to fixing any particular problem, or to doing so in a particular timeframe._