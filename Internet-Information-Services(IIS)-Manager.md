## Application Pool:
   - Application pools allow to isolate the web applications from one another, even if they are running on the same server. This way, if there is an error in one app, it won't take down other applications.
   - Applications pools allow to separate different apps which require different levels of security.
   - Assume scenario where swimmers swim in swimming pool in the areas reserved for them.what happens if swimmers swim other than the areas reserved for them,the whole thing would become mess.similarly iis uses application pools to seperate one process from another.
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