# Overview
So you've followed the steps outlined in https://github.com/heartysoft/quicksilver/wiki/Website-Project and have a website deployment package. This page shows you what you need to do to get it deployed.

# Setup Tasks
Before you can deploy, you need to set up MSDeploy on the target machine. There are a few ways of installing this. You can find details at http://www.iis.net/downloads/microsoft/web-deploy . 

Note: Unless deploying from a remote machine, the deployment service, etc. need not be set up or running. Only an installation of MS Deploy is needed when deploying from the same machine. To deploy from a remote machine, the MS Deploy service does need to be running, and all permissions set accordingly.

You will then need to install .NET 4.5 (or whatever your web app runs on), create an IIS WebSite with the same name as your website (you can find the name in the SetParameters.xml file in the deployable zip created by quicksilver). Make sure the App Pool is running under the correct .NET version, and all usual permissions are as expected. 

# The Deployment
Assuming all requirements are met and the IIS website is ready, to deploy you need to do the following:
1. Unzip the deployable.
1. Run 
```
.\install.bat qa /Y
```
For live, use live instead of qa. This deploys the website using parameters from qa.xml in the same directory.  If you wish to use a different environment, pass that to isntall.bat and ensure environmentName.xml is present in the root.

## Deploying to a remote machine
Any parameters to .\install.bat is forwarded to msdeploy. So, you can do something like .\install.bat qa --computername ... . Of course, for this to work, the MS Deploy deployment service, etc. needs to be set up and running properly on the target machine.

# Using puppet-quicksilver
A good way to get the target machine ready is via puppet-quicksilver. Puppet-quicksilver can set up the target machine, and if you're using puppet, can be used to deploy your web packages too. Puppet-quicksilver is a puppet module available at https://github.com/heartysoft/puppet-quicksilver . 

Puppet-quicksilver depends on the following modules:
* puppet-stdlib https://github.com/puppetlabs/puppetlabs-stdlib 
* puppet-iis: https://github.com/opentable/puppet-iis 
* puppet-reboot: https://github.com/puppetlabs/puppetlabs-reboot 
* puppet-dotnet: https://github.com/justinstoller/puppet-dotnet 
* puppet-windowsfeature: https://github.com/opentable/puppet-windowsfeature
* puppet-powershell: https://github.com/puppetlabs/puppetlabs-powershell

Once you have the necessary modules registered, you can add a website project to a node using the following:

```
node 'machine_name' {
     quicksilver::qs_baseline { 'qs':
     }
     ->
     quicksilver::web_baseline { 'qsweb':
         msdeploy_path => 'c:\vagrant\WebDeploy_amd64_en-US.msi'
     }
    ->
    iis::manage_app_pool {'AppPoolForMyWebsite':
      enable_32_bit           => true,
      managed_runtime_version => 'v4.0',
    }
    ->
    iis::manage_site {'MyWebsite':
      site_path     => 'C:\inetpub\wwwroot\MyWebsite',
      port          => '8057',
      ip_address    => '*',
      #host_header   => 'www.mysite.com',
      app_pool      => 'AppPoolForMyWebsite'
    }
    ->
    quicksilver::qs_website{ 'MyWebsite':
        environment => "qa",
        publishroot => "path\to\publish\root", #The folder containing projectName\v0.0.1-alpha.zip    
        version => "v0.0.1-alpha"
    }
}
```

That's it. If you want, after the first run, you can remove all the entries exception quicksilver::qs_website. This will speed up puppet runs for subsequent deployments. 

With this set up, to deploy a new version, simply change "version" in the manifest.