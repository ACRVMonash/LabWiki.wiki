To use the GPU racks, you'll need an account on the machine that you can connect to. You'll need to get someone who already has an account **with root access** to help you here.

**Steps**

Get whoever is helping you get set up to do the following:
1) SSH in to an existing account: `ssh <THEIR USERNAME>@130.194.248.70`
2) Use the bash terminal to create a new user: `adduser <NAME OF NEW ACCOUNT>`. You'll also need to set a password here, but this can be changed later.
3) Add the user to the sudo group: `usermod -aG sudo <NAME OF NEW ACCOUNT>`
A more detailed set of steps can be found [here](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart).

You can test if your account works by trying to connect yourself:
`ssh <NAME OF NEW ACCOUNT>@130.194.248.70` and entering the password you specified.

Note, if the username on your local machine is the same as your username on the server, you don't need to worry about the `<USERNAME>@<IP>` since it will pass your local username by default.