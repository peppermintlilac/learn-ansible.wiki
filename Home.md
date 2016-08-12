`$ mkdir vagrant_getting_started`

`$ cd vagrant_getting_started/`

`$ vagrant init`
>Vagrant failed to initialize at a very early stage:
>The home directory you specified is not accessible. The home
directory that Vagrant uses must be both readable and writable.
>`You specified: /Users/y/.vagrant.d`

`$ vagrant init --debug`
> very helpful verbose

`# vagrant init`
>A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.

> This places a Vagrantfile 

`# vagrant box add hashicorp/precise64`
>More choices here: https://atlas.hashicorp.com/boxes/search


`  box: Loading metadata for box hashicorp/precise64
  box: URL: https://atlas.hashicorp.com/hashicorp/precise64
  This box can work with multiple providers! The providers that it
  can work with are listed below. Please review the list and choose
  the provider you will be working with.
`

    1) hyperv
    2) virtualbox
    3) vmware_fusion

    Enter your choice: 2
    ==> box: Adding box 'hashicorp/precise64' (v1.1.0) for provider: virtualbox
    box: Downloading: https://atlas.hashicorp.com/hashicorp/boxes/precise64/versions/1.1.0/providers/virtualbox.box
    ==> box: Successfully added box 'hashicorp/precise64' (v1.1.0) for 'virtualbox'!
    bash-3.2`