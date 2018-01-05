## Connecting 

To access synergy it is necessary to login with vpn prior to using ssh to connect.

Point your browser to the vpn address you were provided when you received your login credetials.  Log in and follow the prompts to download the appropriate client for your OS.  

You'll only have to do this once.  Next time you can either use the client or your web browser and you'll be prompted to log in.  

Note that some browsers may complain about the site not being secure.  You can safely ignore this.  In Chrome click on 'Advanced`.

## Logging in 
Once logged in to the vpn you can access the server via ssh using your provided credentials.  To do this you'll need to use the command line.  

On Mac you can use the Terminal program, however, on Windows you'll need to download [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/) and setup a new ssh connection using your login details.  

On Mac in Terminal type:
```
ssh username@server.com
```
replacing with your provided login details and you'll be prompted for the password.

Now you should be logged in a ready to go!
