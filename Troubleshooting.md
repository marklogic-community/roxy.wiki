General troubleshooting notes. 

* In deploy/build.properties, I have app-port and I set up app-port-admin for a second HTTP server. I added the HTTP server XML to deploy/ml-config.xml, but the replacement isn't working right. In <port>@ml.app-port-admin</port>, the replacement script is only seeing "@ml.app-port", so I end up with <port>8123-admin</port>. What gives?

The replacement script is not greedy -- it replaces the first string it finds that matches a variable. Workaround: instead of setting "app-port-admin", set "admin-app-port". 
