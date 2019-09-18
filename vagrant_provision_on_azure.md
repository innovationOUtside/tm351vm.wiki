1. Download the zip from `https://github.com/innovationOUtside/tm351vm` , unzip it or clone it using git:

`git clone https://github.com/innovationOUtside/tm351vm --depth 1 --branch=master ~/tm351vm`


2. Add some security... open the system config file `tm351vm/build/jupyter-base/services/jupyter.service` in an editor and at the end of the `ExecStart` line change it to something like:

`--NotebookApp.token=myImpossiblyHardToGuessToken`

2.5 Disable provisioning of the Mongo shard activity for now (it often struggles to seed properly). In the downloaded file `tm351vm/build/monolithic_build.sh`, comment out with a `#` prefix the line:

`# source $BUILDDIR/mongo/sharded/mongo_cluster.sh`

3. On the command line: 

```
vagrant box add azure https://github.com/azure/vagrant-azure/raw/v2.0/dummy.box
vagrant plugin install vagrant-azure
```

4. Install the Azure CLI tools: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli . On a Mac, this is:

`curl -L https://aka.ms/InstallAzureCli | bash`

5. Set up the CLI tools - login with your personal Azure credentials: 

`az login`

6. The login responds with settings file that includes an `id` value. Use this value to set an `AZURE_SUBSCRIPTION_ID` environment variable.  The ID can also be found from https://portal.azure.com/#blade/HubsExtension/MyAccessBlade/resourceId/ — select the subscription plan and the ID can be found from the Overview sidebar selection. On a Mac:

`export AZURE_SUBSCRIPTION_ID=???`

7. Create an Azure app and use the returned config to set more env vars:

```
az ad sp create-for-rbac --name tm351vm
export AZURE_TENANT_ID= #use tenant
export AZURE_CLIENT_ID= #use appId
export AZURE_CLIENT_SECRET= #use password
```

8. Copy the build file over as the Vagrantfile and run vagrant using the `azure` provisioner:

```
cp Vagrantfile.build Vagrantfile
vagrant up --provider=azure
```

9.  Define a security rule to open up the Jupyter port (the `--nsg-name` can be looked up from the response to `az network nic list -g tm351azuretest`, which returns a JSON list containing one object, the `name` attribute of which gives the required value):

```
az network nsg rule create -g tm351azuretest --nsg-name tm351azurevmtest-vagrantNSG --priority 130 --direction Inbound --destination-port-ranges 8888 --access Allow --name port_8888

```

10. Check the IP address of the Azure VM:

`az vm list-ip-addresses`

11. Go to `IPADDRESS:8888` (i.e. port `8888`) and you should see the notebook.

You can use your token (`myImpossiblyHardToGuessToken`) to log in (at the bottom of the page, you could enter the token and set an easier to remember password).

To get to OpenRefine, use `IPaddress:8888/port/3334/` (the trailing slash is required or the styling breaks).

12. Tear down the Azure VM and delete all associated resources so we don't continue to pay for them...

`vagrant destroy`

*H/T Rod Norfor for the correct formulation of the security rule.*