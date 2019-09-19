In [Azure](https://portal.azure.com/#home), create a new *Ubuntu Server 18.04 LTS* VM in a new resource group (eg `tm351vm`), setting it to use a username and password and enabling the ssh port 22.

From a terminal on your computer, ssh in (Azure will give you a Connect tab with an ssh connection command) and clone the build repo:

```
git clone https://github.com/innovationOUtside/tm351vm --depth 1 --branch=master ~/tm351vm
cd ./tm351vm/build/
```

Either, edit the system config file:

`sudo nano jupyter-base/services/jupyter.service`

and at the end of the `ExecStart` line change it to something like:

`--NotebookApp.token=myImpossiblyHardToGuessToken`

then Ctrl-x  and Y to save and exit the nano editor.

Or, let the machine do it:

`sed -i -E "s/--NotebookApp\.token=/--NotebookApp.token=myImpossiblyHardToGuessToken/" jupyter-base/services/jupyter.service`

(Use `sudo sed ...` if you get a permissions error and the change isn't made.)

Also edit the build bootstrapper; again, either:

`sudo nano edit monolithic_build.sh`

and comment out the line that builds the mongo sharded demo; this sometimes seems to get stuck (ctrl-c may help it along) but we don't need it for most of the activities and we can always build just that item later. Comment out with a `#` prefix the line:

`# source $BUILDDIR/mongo/sharded/mongo_cluster.sh`

or:

`sed -i "s/source \$BUILDDIR\/mongo\/sharded\/mongo_cluster\.sh/# source \$BUILDDIR\/mongo\/sharded\/mongo_cluster.sh/" monolithic_build.sh`

Now we can build the environment:

`sudo ./monolithic_build.sh`

While that's building, in the Azure portal, go to the VM, and from the sidebar *Settings* select *Networking*

Add an inbound port rule with destination port ranges set to `8888`, Any protocol and a sensible name: `jupyter_8888`

When the VM has finished building, you should see a public IP address for it.

Go to that `IPaddress:8888` (i.e. port `8888`) and you should see the notebook.

You can use your token (`myImpossiblyHardToGuessToken`) to log in (at the bottom of the page, you could enter the token and set an easier to remember password).

To get to OpenRefine, use `IPaddress:8888/port/3334/` (the trailing slash is required or the styling breaks).