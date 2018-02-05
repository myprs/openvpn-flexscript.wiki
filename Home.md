# openvpn-flexscript

OpenVPN-flexscript is a simple framework, written with the intention to get around the challenges of using the build-in OpenVPN scripting hooks for managing a mid size number of clients with more or less individual configurations. 

It is a shell script, which was written with extensibility in mind, does not bring any actual function with it, except for some sample plugins and modules. It's main purpose is to enable the admin to run one or more OpenVPN server instances with limited user rights and not loosing the ability to integrate configuration, that needs higher privileges, e.g. altering firewall settings or setting routes.

Maybe I will issue some plugins, I do use for public consumption. 

## Motivation
As I am running some OpenVPN tunnels in my every day job for a decade now, I have been working around the challenges. OpenVPN is a nice tool, which gives you everything you need for implementing the functionality, you and your Users need. The downside oft this is that OpenVPN is a rich software, which needs some good knowledge about its inner working and is far away from being a plug and play tool.

As the demand for individual configuration for my tunnel users increased over time, I needed means to structure the setup in a central place and a consistent manner, so it will be more intuitive to my co-workers, what they need to configure.

On the other hand the setup needed to consider

* security
* flexibility
* extensibility
* performance
* manageability

This lead to this framework, which 

 * will elevate its user rights by using the sudo in two steps;
 * uses a file structure, that can manage a set of modules and plugins, containing the individual functionality (not included!); 
 * this structure does model the OpenVPN "script-type" workflow, to enable the administrator to define at what point which functionality has to be performed;
 * has the mechanism of building a "assembly file" (actually just concatenating the module and plugin code into one file) to avoid performance issues as much as possible.
 * using the source mechanism instead calling each script on its own, to be as effective as possible.


### On a word about security

Using shell script is not the best choice when it comes to security, especially if you are processing user input. I did choose shell script as it was the tool my colleagues and me are most familiar with and will have the least effort to get started with. A second point was that with shell script a "plugin system" can be easily build by just sourcing shell script code. At the time of writing there is a questionable design decision, namely having the script, being run by the OpenVPN executable itself, also assemble the module and plugins into an assembly file. This is being consumed by the shell-script itself. This will be changed in a later version.  

So I strongly recommend against using the OpenVPN-flexscript to process the OpenVPN script-type "auth-user-pass-verify", because it hands over data to the script, which would be processed directly by the shell. This opens the door for code injection.

If you consider the common name of your certificates "user data", the use of this script will be a security risk and should not be considered at all.

Anyhow, if you have higher security requirements, make sure to understand what the code does and make a good decision on using it or decide against it. 

## Guarantee / Legal stuff

The only guarantee I will give you that this software may contain bugs and may not safe to use. By using this software you agree in not holding the programmers and publishers liable for any damage or disadvantages of any kind, you will suffer.

## Quick start

* [Basic Concepts](Basic-Concepts)
* [Quickstart](Quickstart)

