# Computer Setup
### OS

Configurating the computer which will execute and host all the activity of a node needs to be able to support the needed software and hardware, because of this a Linux based operating systems is prefered. Within the project a Ubuntu based version of Linux was used, Pop OS. However any version newer then 17.10 of Ubuntu will be suitable.In the following Guide a step by step process covers the process of setting a device up with [Pop OS](https://linoxide.com/distros/install-pop_os-system76/).

### Docker

Installing docker is a major component in the system setup before having the whole project in motion. This detailed [Guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) which covers many components of the process of incorporating and using docker within Linux will cover all that is needed for our use case. 

Following the steps regarded within the provided guide will familiarize you with how to setup the other components needed for the monitoring system. The Last step can be disregard as it covers uploading and sharing content which is not needed. 

### SDR Setup

* RTL-SDR setup is summarized with the following commands listed in the Driver [Installation](https://ranous.files.wordpress.com/2018/02/rtl-sdr4linux_quickstartv2-18.pdf) section in the guide by Kenn Ranous. To test if your RTL-SDR is properly recognized when connected type the following command in terminal: `rtl_test -t`

* HackRF setup is summarized with the following commands listed in the [Github](https://github.com/mossmann/hackrf/wiki/Operating-System-Tips) page of the HackRF developer, Michael Ossmann. Through following the prepare instruction and installation through package manager, your system will be ready to use a HackRF. Testing the HackRF connection, once the installation is complete, can be done through the following command in terminal: `hackrf_info`

# Docker Images and Containers
### ElasticSearch

### GammaRF

### GPSD