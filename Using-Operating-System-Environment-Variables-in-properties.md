In some cases you might want to use Operating System environment variables for your configurations.

Take for example a username and password. Rather than placing your super secret password in the .properties file you want to set it in the OS environment.

```
$ export MY_PASSWORD=asupersecret
$ ./ml local deploy modules
```

Roxy doesn't currently support this operation out of the box. Luckily it's super simple to make it work. All you need to do is add a function to the deploy/app_specific.rb file.

```ruby

  # this line creates a "backup" of the original initialize method
  alias_method :original_init, :initialize

  # this method replaces the original intitialize
  def initialize(options)
    
    properties = options[:properties]

    # now you can add or set any property you like by accessing it from the OS environment
    # note how I put the if at the end. That means it only sets the property if the env variable is legit.
    properties['ml.server'] = ENV['my_server'] if ENV['my_server']

    # you can even get tricky and use the current roxy environment (local, dev, prod)
    environment = properties["environment"]
    if environment == "local"
      properties['ml.important-password'] = ENV['local_password']
    elsif environment == "prod"
      properties['ml.important-password'] = ENV['prod_password']
    end

    # although I would probably write the above like so instead:
    environment = properties["environment"]
    properties['ml.important-password'] = ENV["#{environment}_password"]

    # it's super important to call the original init last
    original_init(options)
  end
```

Now when you run any Roxy command the properties you set from the Environment variables are instantly available and set.

To test this out use the info command:

```
$ ./ml local info
```