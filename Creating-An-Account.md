To use the GPU racks, you'll need an account on the machine that you can connect to. You'll need to get someone who already has an account **with root access**, which will be the current server admins. Please contact one of the server admins to set up an account for you.

The current server admins are:
- Yan Zuo (**Primary**) (Desk B5, Lab G15)
- Luis Guerra Fernandez (**Secondary**) (Desk B6, Lab G15)
- Gil Avraham (**Secondary**) (Desk B7, Lab G15)

Each user that is not a server admin will **not** be given root access; this is to ensure that everyone works with the servers in a consistent way (*i.e.* through docker or a virtual environment).

**Steps for the Server Admin**

The server admin should set up a new account by doing the following:
1) SSH in to an existing account: `ssh <ADMIN USERNAME>@130.194.140.117`
2) Use the bash terminal to create a new user: `adduser <NAME OF NEW ACCOUNT>`. You'll also need to set a password here, but this can be changed later.
3) Add the user to the docker group: `usermod -aG docker <NAME OF NEW ACCOUNT>`. This will add the account to the docker group and allow the usage of dockers.

You can test if your account works by trying to connect yourself:
- For GX1: `ssh <NAME OF NEW ACCOUNT>@130.194.140.117` and entering the password you specified.
- For GX2 `ssh <NAME OF NEW ACCOUNT>@130.194.130.9` and entering the password you specified.

Note, if the username on your local machine is the same as your username on the server, you don't need to worry about the `<USERNAME>@<IP>` since it will pass your local username by default.