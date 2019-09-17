A version of the TM351 VM can be provisioned on Digital Ocean in the following way:

- download the zip file from https://github.com/innovationOUtside/tm351vm or clone it using git:

`git clone https://github.com/innovationOUtside/tm351vm --depth 1 --branch=master ~/tm351vm`

- on Digital Ocean, create a token from https://cloud.digitalocean.com/account/api/tokens

- copy the token an assign it to an environment variable on your computer. On a MAC:

`export DIGITAL_OCEAN_TOKEN="YOUR TOKEN HERE"`

- install the Digital Ocean vagrant provisioner: `vagrant plugin install vagrant-digitalocean`

- create an ssh key pair by running `ssh-keygen -t rsa` — this should create the keypair in ~/.ssh/id_rsa` .

- add some security... open the system config file `tm351vm/build/jupyter-base/services/jupyter.service` in an editor and at the end of the `ExecStart` line change it to something like:

`--NotebookApp.token=myImpossiblyHardToGuessToken`

- disable provisioning of the Mongo shard activity for now (it often struggles to seed properly). In the  downloaded file `tm351vm/build/monolithic_build.sh`, comment out with a `#` prefix the line:

`# source $BUILDDIR/mongo/sharded/mongo_cluster.sh`

- copy the `Vagrantfile.build` file to `Vagrantfile`; from the command line:

```
cd tm351vm
cp Vagrantfile.build Vagrantfile
```

- run `vagrant up --provisioner digital_ocean` and keep a note of the IP address that is assigned to the Droplet

> If there are old ssh keys in DO they may need deleting. For example, if provisioning *really* hangs after the IP address assigned (it takes a long time to get passed this step even on a good day...) delete any pre-existing `ssh` key named `Vagrant` from https://cloud.digitalocean.com/settings/security

If you didn't spot the IP address, you can find it on the Digital Ocean online console.

Go to `IPADDRESS:8888` (i.e. port `8888`) and you should see the notebook.

You can use your token (`myImpossiblyHardToGuessToken`) to log in (at the bottom of the page, you could enter the token and set an easier to remember password).

To get to OpenRefine, use `IPaddress:8888/port/3334/` (the trailing slash is required or the styling breaks).

The normal vagrant commands work for managing the droplet althoiugh if you halt a droplet *you will still pay for it*.

To destroy the droplet and remove it from Digital Ocean (so you don't keep paying for it), run: `vagrant destroy`.

*(To manage costs, I think you pay less for storing snapshots. I haven't tried grabbing a snapshot of a droplet and then trying to manage it through the Digital Ocean website.)*