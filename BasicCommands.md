Here are some **basic and useful Linux commands** you should know:

### **File & Directory Management**

* `pwd` → Show current directory path
* `ls` → List files and folders in the directory
* `ls -lah` → List with details (including hidden files)
* `cd foldername` → Change directory
* `cd ..` → Move up one directory
* `mkdir foldername` → Create a new folder
* `rm filename` → Delete a file
* `rm -r foldername` → Delete a folder and its contents
* `cp file1 file2` → Copy a file
* `cp -r folder1 folder2` → Copy a folder
* `mv file1 newlocation/` → Move a file
* `mv oldname newname` → Rename a file

### **File Viewing & Editing**

* `cat filename` → Show file content
* `nano filename` → Open file in nano editor
* `vim filename` → Open file in Vim editor
* `touch filename` → Create an empty file
* `head filename` → Show first 10 lines of a file
* `tail filename` → Show last 10 lines of a file
* `less filename` → View file with scroll

### **User & Permissions**

* `whoami` → Show current username
* `id` → Show user ID and group
* `chmod 777 filename` → Change file permissions
* `chown user:group filename` → Change file owner
* `sudo command` → Run command as root
* `su username` → Switch user

### **System Monitoring & Management**

* `top` → Show running processes
* `htop` → Advanced system monitor (if installed)
* `ps aux` → Show all running processes
* `kill PID` → Kill a process by PID
* `free -h` → Show memory usage
* `df -h` → Show disk space usage
* `du -sh foldername` → Show folder size

### **Networking**

* `ip a` → Show network interfaces
* `ping google.com` → Check internet connection
* `curl -I website.com` → Get website header
* `wget URL` → Download a file
* `scp file user@server:/path/` → Copy file via SSH

### **Package Management**

**For Debian-based (Ubuntu, Debian, etc.):**

* `sudo apt update` → Update package list
* `sudo apt upgrade` → Upgrade installed packages
* `sudo apt install package` → Install a package
* `sudo apt remove package` → Remove a package

**For RHEL-based (CentOS, Fedora, etc.):**

* `sudo yum update`
* `sudo yum install package`
* `sudo yum remove package`

### **Other Useful Commands**

* `echo "Hello, World!"` → Print text
* `history` → Show command history
* `clear` → Clear terminal screen
* `alias ll='ls -lah'` → Create a shortcut command
* `date` → Show current date and time
* `cal` → Show calendar
