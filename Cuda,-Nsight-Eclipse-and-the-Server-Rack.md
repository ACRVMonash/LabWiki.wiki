# Cuda, Nsight Eclipse and the Server Rack

If you are developing CUDA kernels, it is nice to be able to use Nsight Eclipse edition. You can easily develop the code on your local machine and then run it on the server rack (or any other remote machine for that matter) from within the Eclipse IDE.

1. File -> New -> CUDA C/C++ Project
2. Enter a project name, select executable (Empty Project in this example), and click Next.
3. Select device linker mode as ‘whole program compilation’, and versions of PTX and GPU code (you can select multiple). Click Next.
4. Click on Manage and enter the details (user name and ip address) of your remote system. Select system type as SSH. Finally click Finish. Eg: host name = 130.194.248.70, user name = "john"
5. If you get the error (*Failed to connect sshd on “x.x.x.x”: ProxySOCKS5: com.jcraft.jsch.JSchException: java.net.SocketException: Can’t connect to SOCKS proxy:Connection refused*) while connecting to the remote machine, Go to Window — > preferences — > General -> Network. Make the Active Provider -> Direct, where all the proxy entries are unchecked.
6. Create a folder on the remote machine and set the path of this folder as the Project Path. Browse the CUDA toolkit path from remote system. Also select the CPU architecture (x86–64 bit in this example) of the remote system. Click Finish.
7. File -> New -> File
8. Enter a file name (fileName.cu) and click Finish.
9. Write some code (eg 
`#include <stdio.h>
int main(int argc, char **argv) {
	printf("Hello!");
	return 0;
}`)
10. Right click on the project folder and click on properties.
11. Build -> Target Syatem. Confirm the remote system details.
12. Build the project locally. (Can use the hammer icon).
13. Right click on the project folder. Properties -> Run/Debug Settings -> Edit. Go to remote tab. Choose remote connection as local. Select ‘upload local executable’. Browse the path of the executable from your local system.
14. Go to local tab and provide the path of the file containing main function. Click Apply / OK.
15. Right click on the project folder. Run As -> Remote C/C++ application.
16. Check the result in the console.
