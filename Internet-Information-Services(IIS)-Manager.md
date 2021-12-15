## IIS:
   - IIS is Windows Service that allows to host and manage a website on **Windows** system (this is similar to Apache on Linux)
   - IIS can be installed on Windows Client machine(e.g. Windows 7, 8, 9) or Windows Server Machine (e.g. Windows 2012, 2016, 2019)

## Application Pool:
   - Application pool allows isolating the web applications from one another, even if they are running on the same server. This way, if there is an error in one app, it won't take down other applications.
   - Application pool allows separating different apps that require different levels of security.
   - Application pool allows stopping an app without stopping the whole IIS Server.
   - Assume a scenario where swimmers swim in the swimming pool in the areas reserved for them. What happens if swimmers swim other than the areas reserved for them, the whole thing would become a mess. Similarly, IIS uses application pools to separate one process from another.
   - Resource: https://www.developer.com/net/asp/article.php/2245511/IIS-and-ASPNET-The-Application-Pool.htm

## Create an application pool:
   - IIS Manager:
     ![IIS config](https://github.com/thaqueubc/Office_Work/blob/main/images/wix16.jpg)
   - Set the property using an *Include* file (e.g. ComponentSettings.wxi)
     ![IIS config](https://github.com/thaqueubc/Office_Work/blob/main/images/wix18.jpg)  
   - Create a **Source** file (e.g. IISComponents.wxs)
     ![IIS config](https://github.com/thaqueubc/Office_Work/blob/main/images/wix17.jpg)  
   - Add the IISComponent file in Product.wxs as a feature. (include that in the installation process)
     ![IIS config](https://github.com/thaqueubc/Office_Work/blob/main/images/wix19.jpg)  

## Quote inside of a String:
   - To write a double quote inside of a double-quoted string either use **&quote;** or use the following approach.
        ![quote issue](https://github.com/thaqueubc/Office_Work/blob/main/images/9.jpg)  
## How IIS works:
   - When we build/compile a .net project, it creates a **dll** in **Project root -> bin -> debug ** folder. If we want to use this project in any other project as a reference, then we need to add the dll.
        ![IIS config](https://github.com/thaqueubc/Office_Work/blob/main/images/iis1.jpg) 
   - The Path to create a dll is defined here.
        ![IIS config](https://github.com/thaqueubc/Office_Work/blob/main/images/iis3.jpg) 
   - When we build a project and run it using Local IIS, it creates a virtual directory, where all files are published/installed.
       ![IIS config](https://github.com/thaqueubc/Office_Work/blob/main/images/iis2.jpg) 

## Setup and Publish an application using IIS Server Manager:
   - Create Application folders on C Drive and Copy Paste the Published folders.
   - Grant the Full Access to Read and Write to this folder(Follow Joe's Document).
   - On IIS Server Manager, **Add an Application Pool**.
      
      ![IIS - add app pool](https://github.com/thaqueubc/Office_Work/blob/main/images/iis5.jpg) 
   - Next, Open **Advance Setting** and Check the Identity. Identity has to be **ApplicationPoolIdentity**
      ![IIS - add app pool](https://github.com/thaqueubc/Office_Work/blob/main/images/iis8.jpg) 
   - **Add an Application** under the Site -> Default Website.
        ![IIS - add site](https://github.com/thaqueubc/Office_Work/blob/main/images/iis4.jpg) 
   - Open **EPASSReportsUI -> Manage Application -> Advance Settings** and check the Application Pool and the Physical Path
       ![IIS - add site](https://github.com/thaqueubc/Office_Work/blob/main/images/iis6.jpg) 
   - Next, Open **Authentication -> Anonymous Authentication -> Edit**. Only  Anonymous Authentication should be enabled and all others should be disabled. 
        
        ![IIS - add site](https://github.com/thaqueubc/Office_Work/blob/main/images/iis7.jpg) 