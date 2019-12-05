Resources relating to the TM351 VM

## Installing the VM from VagrantCloud

- download and install [Virtualbox](https://www.virtualbox.org/wiki/Downloads);
- download and install [vagrant](https://www.vagrantup.com/downloads.html);
- download the [Vagrantfile.vagrantcloud](https://raw.githubusercontent.com/innovationOUtside/tm351vm/master/Vagrantfile.vagrantcloud) from this repo and name the file `Vagrantfile`;
- on the command line in the directory containing the `Vagrantfile`, run: `vagrant up`.

The first time you run this command, `vagrant` should download and install the virtual machine from VagrantCloud.

## Building the VM on Remote Hosts

The following pages provide recipes for building or provisioning the TM351 VM on a variety of cloud hosts.

Free credits for using such services are often available. For example, a range of benefits for various providers can be accessed via the [Github Education Pack](https://education.github.com/pack).


- [Launch TM351 VM Button on Azure](https://github.com/rtcn2/tm351vm/tree/master/build/build-azurevm)
- [[Manual installation on Azure|build_on_azure]]
- [[Manual installation on Azure from a Windows / Mac / Linux Desktop CLI|build_on_azure_from_cli]]
- [[vagrant provisioning on Azure|vagrant_provision_on_azure]]
- [[vagrant provisioning on Digital Ocean|vagrant_provision_on_digital_ocean]] 



## Affiliate Links

Signing up for offers from the following links may eventually trickle credits back to me to support further exploration of hosting on the corresponding providers:

 - [*$50 over 30 days* free credit on new DIGITAL OCEAN accounts](https://m.do.co/c/0dc8918c828f)