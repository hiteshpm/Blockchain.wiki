### Prerequisites

NOTE 1): Run below command to install the Prerequisites

     curl -O https://hyperledger.github.io/composer/prereqs-ubuntu.sh

     chmod u+x prereqs-ubuntu.sh

      ./prereqs-ubuntu.sh

       2)use manual below steps in case script not work


**A)Install cURL**

--> Download from the link    (https://curl.haxx.se/download.html) or

--> in Ubuntu use following command to install cURL

     sudo apt install curl  (it will ask sudo root user password)

-->Once installed you can use it as follows to see the headers:

$ curl -I https://www.google.co.in/

output: it will show header with some information:



**B)Docker and Docker Compose**

    1. Uninstall old versions: Older versions of Docker were called docker or docker-engine. If these are installed, uninstall them:

         sudo apt-get remove docker docker-engine docker.io

   2.Get Docker CE(Community edition) for Ubuntu: we will Install using the repository(some other ways are also there).Before you install Docker CE for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and update Docker from the repository.

    a**.Set up the repository**

      1. Update the apt package index:

         sudo apt-get update

      2. Install packages to allow apt to use a repository over HTTPS:

          sudo apt-get install \
               apt-transport-https \
               ca-certificates \
               curl \
               software-properties-common

       3.Add Docker’s official GPG key:
         
          curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

       4.Verify that you now have the key with the fingerprint 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88, by searching for the last 8 characters of the fingerprint.

            sudo apt-key fingerprint 0EBFCD88
 
        5.Use the following command to set up the stable repository. You always need the stable repository, even if you want to install builds from the edge or test repositories as well. To add the edge or test repository, add the word edge or test (or both) after the word stable in the commands below.

             sudo add-apt-repository \
                  "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
                  $(lsb_release -cs) \
                  stable edge" 
    


       ** b.Install Docker CE**

        1. Update the apt package index:

           sudo apt-get update
        
        2.Install the latest version of Docker CE, or go to the next step to install a specific version. Any existing installation of Docker is replaced.

            sudo apt-get install docker-ce

    **NOTE:**  On production systems, you should install a specific version of Docker CE instead of always using the latest. This output is truncated. List the available versions.

            sudo apt-get install docker-ce=<VERSION>
     

  
        3.Verify that Docker CE is installed correctly by running the hello-world image:

          sudo docker run hello-world


**REFERENCE:**  https://docs.docker.com/install/linux/docker-ce/ubuntu/

**install docker-compose:**

  sudo apt install docker-compose

NOTE:run "docker ps " command 
        if you will get permission denied error than do following things: first check some things by using following 
        command


      cmd1:  systemctl unmask docker.service
      cmd2:  systemctl unmask docker.socket
      cmd3:  systemctl start docker docker.service
 

**C)Install go lang:**

   1.cd /tmp
     wget https://dl.google.com/go/go1.11.linux-amd64.tar.gz
   
   2.sudo tar -xvf go1.11.linux-amd64.tar.gz
      
   3.move to folder   

     sudo mv go /usr/local

    

   **Setup Go Environment:**
        1.First, you will need to check that you have set your $GOPATH environment variable.

           echo $GOPATH   (if nothing display after this cmd than we need to set our GOPATH)

        2.setup in shell profile(recommended)
           GOROOT is the location where Go package is installed on your system.
           GOPATH is the location of your work directory. For example here directory is 

          Open your `.profile`file and add global variable as follow at the end of the file. You may want to add this into .zshrc or.bashrc file as per your shell configuration.

        go to sudo vim ~/.bashrc  and append following variables and save file.


          export GOROOT=/usr/local/go
          export GOPATH=$HOME/go
          export PATH=$GOPATH/bin:$GOROOT/bin:$PATH


        3. Update current shell session
           source ~/.profile

         This will allow you to use go commands without restarting your terminal.
        
        
        3.Set the $GOPATH environment variable.(temporary)
            
           export GOPATH=$HOME/go

           export PATH=$GOPATH/bin:/usr/local/go/bin:$PATH

REFERENCE: https://tecadmin.net/install-go-on-ubuntu/

D).install latest version of nodejs
  
   curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -

   sudo apt-get install -y nodejs

   node -v and npm -v (for version check)

  npm install npm@5.6.0 -g(install npm version 5.6.0)

Reference: https://nodejs.org/en/download/package-manager/

E)install Python

  sudo apt-get install python
  
  python --version 


  ###   Install platform specific Binaries and Docker Images
   
    1.we will install the Hyperledger Fabric platform-specific binaries.Please execute the following command from within the directory into which you will extract the platform-specific binaries:

        curl -sSL https://goo.gl/6wtTN5 | bash -s 1.1.0  (now this one clone the sample and also install all binaries) 

    2.  clone the fabric-sample(Don't use sudo for this)
      
        git clone -b master https://github.com/hyperledger/fabric-samples.git

        



   
            



