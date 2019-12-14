By default, build agents run as a service. However this means that they run without a user interface which can make it hard to debug.

The following instructions are used at Wiresmith Technology to make the UI visible. However they come with a significant side effect - the user needs to auto-login so anyone with access to the PC is logged in as that user and they can access the password of that user.

1. To limit the security exposure, create a user to run the build server.
2. Use [this tool](https://docs.microsoft.com/en-us/sysinternals/downloads/autologon) to configure the new user to log on automatically.
3. Download/Create your build agent. This process depends on the build server you are using but we want to end up with the agent executable and the command used to call it. Do not install it as a service.
4. Create a scheduled task in Windows to run the agent. Set it to run after login. Make sure to disable the timeout "stop the task if it runs longer than"

Now when a build runs you should be able to see LabVIEW running.