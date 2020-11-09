Victor Delcarmen’s Portfilio

Welcome to my portfolio my Name is Victor Delcarmen a current student at Northern Essex Community College, currently working on finishing my Associates degree and transferring to receive my Bachelors. My current goal is to expand my knowledge in Python and IT, I currently work as a Service Desk Support at NWN, my job consist of assisting various clients with technical issues.

Linux Administration is a course In NECC that focuses on Linux Servers like CentOS and Ubuntu, this course improves the functionality and understanding of Linux systems.
Below are examples of commands like grep, sed, awk and the installation process of the CentOS linux server.

centOS installation
CentOS is a linux based server that is very popular because of its quality and affordability, this OS is a requirement in our Linux Administration class, all of the examples below were done using this operating system. 
 

![](https://user-images.githubusercontent.com/74167623/98506501-a7d9bb80-2229-11eb-9f77-6e7a59f10bbb.png)

Above is an installation error that can be solved by creating the virtual machine without and OS, you can create the virtual machine with its setting without having to install the OS, doing this removed this almost unsolvable error and allowed me to continue my install.

![](https://user-images.githubusercontent.com/74167623/98506659-ff782700-2229-11eb-8d5b-e2e0e1dbff61.png)
 
In this Portion of the installation we are choosing the Software Selection, Installation Destination, Network settings and at a later part the user and root password.

![](https://user-images.githubusercontent.com/74167623/98506776-4239ff00-222a-11eb-8cff-af068f031fb9.png) 

If everything install properly this windows will appear showing you the Terminal or the non GUI version of the Cent OS server, here you will place your username and password credentials.





Grep
The grep command is a useful command that allows you to search for content in a file, in its simples form this command will find you anything you seek for, this is a command with many options and combinations and takes time to fully master.

![](https://user-images.githubusercontent.com/74167623/98506907-7f9e8c80-222a-11eb-9542-d7c8f07f03fe.png)
 

Print all lines where birthdays are in January


![](https://user-images.githubusercontent.com/74167623/98506968-a361d280-222a-11eb-9622-113d7bb0e51f.png)
 
In this example we’re simply looking for the number one since it’s the month of January, The birthday is located after the zip code so we simply search for a 1 after the colon and include the h option to avoid printing the filename. 


Print all lines that don't contain 834 

![](https://user-images.githubusercontent.com/74167623/98507179-15d2b280-222b-11eb-91cc-3be1ced7b575.png)
 
In this example we’re using the –v option to invert the search, here we’re searching for lines that don’t contain 834.

Sed
The sed command is a very useful tool when it comes to searching or limiting the display of contents, this command can is also good for deleting or replacing content. Before the Linux Administration class I had no idea what this command, this command is still not one of my favorites but a good one to learn.

Print lines 7 through 11
 
![](https://user-images.githubusercontent.com/74167623/98507298-4b779b80-222b-11eb-802d-aa91ae8c450d.png)

In this simple example we’re using the -n option to only display the matched result, 7 is the starting criteria and 11 in the end, this is a perfect way to limit the number of lines displayed in a file.

Delete lines containing Lane
 
![](https://user-images.githubusercontent.com/74167623/98507430-942f5480-222b-11eb-8701-89cd706368f5.png)

In this example we’re using sed to delete on the lines containing Lane, we do this by adding the d option after the forward slash, only the lines without Lane will be displayed

Append three asterisks to the end of lines starting with Fred

![](https://user-images.githubusercontent.com/74167623/98507837-64348100-222c-11eb-9ff9-8edae997dd3e.png)
 
In this simple example we are searching expecifically for lines beginning with Fred, we do this by adding the up arrow, we also include the option “a” which tells sed to append it at the end of the line.


Awk
 
![](https://user-images.githubusercontent.com/74167623/98507890-7f06f580-222c-11eb-90fc-a114ea2b4a00.png)

Awk is a useful command for content manipulations in other words it allows you to transform data into your desire, as show above it can also be used to simply display contents in a file.

Print all the phone numbers
 
![](https://user-images.githubusercontent.com/74167623/98508062-cc836280-222c-11eb-9b6e-b699dc672088.png)

In this example we’re trying to display only the phone numbers in the file, to achieve this we join the forces of print and split.
In the print side $0 is used to represent the contents in a line, $2 and $3 refers to the sections of the line separated by a space. Split also uses $0 to use all of the content of the line with a combination of “a”, this a option tells split to create an array with items being separated by a Colom “:” and print will display the contents in second spot of the array.

 

Print Mike 's campaign contributions. Each value should be printed with a leading dollar sign; e.g., $250 $100 $175

![](https://user-images.githubusercontent.com/74167623/98508400-6c40f080-222d-11eb-91b1-5fca40b042ef.png)
 
In this example were only displaying Lines containing Mike we’re also using “split” to create and array, in this array sections; 1,2,3,4, and 5 are being displayed. After the array we’re using gsub to replace the number without the dollar sign in front, the numbers in quotes are going to replace the numbers inside the forward slashes, the numbers in these slashes don’t have the dollar sign in front on them.
 

Add $10 to Chet 's second contribution

![](https://user-images.githubusercontent.com/74167623/98508400-6c40f080-222d-11eb-91b1-5fca40b042ef.png)
 
Here were using awk to search for Chet specifically, we’re also using gsub which allows us to change the contents of the specified criteria, before the amount of the second contribution was 95 but after adding 10 to 95 it became 105.


