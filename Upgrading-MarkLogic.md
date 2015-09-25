When you upgrade the version of MarkLogic that a project is deployed to, you may need to make some changes to your Roxy configuration. 

Best practice is to [upgrade Roxy itself first](https://github.com/marklogic/roxy/wiki/Upgrading-Roxy), make sure it works, then upgrade MarkLogic and make the necessary adjustments. 

## Upgrading from ML7 to ML8

- change the `server-version` property from 7 to 8
- In MarkLogic 8, [REST API instances must use the declarative rewriter](http://docs.marklogic.com/guide/relnotes/chap4#id_43618). 
  - Make the following property change for --app-type=rest applications: `url-rewriter=/MarkLogic/rest-api/rewriter.xml`
  - For --app-type=hybrid, see the fix suggested in [issue #416](https://github.com/marklogic/roxy/issues/416) 
  - --app-type=mvc is not affected by this change
- Remove `error-format` from rest-api/config/properties.xml

