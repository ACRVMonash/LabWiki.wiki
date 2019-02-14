# Creating a new user profile

# Connecting to your account
## Through the terminal
You can connect to your account through the terminal by typing the command `ssh 130.194.248.70`. If you type `ssh -X -C 130.194.248.70`, you'll get a slight performance increase (-C enables compression) and be able to use graphics such as nautilus (-X enables graphics usage).

For added convenience, you can add the following alias to your .bashrc file:

`alias cr1="sshpass -p <YOUR PASSWORD> ssh -C -X 130.194.248.70"` 

_after_ installing sshpass (`sudo apt-get install sshpass`). Then you will be able to connect to the server rack by simply typing `cr1` into the terminal.

## Through nautilus
You can also connect to the ssh server directly through nautilus. To do this, simply click on the **connect to server** button and type in  `ssh://<IP>` (in this case IP is 130.194.248.70).

