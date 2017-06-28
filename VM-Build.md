## VM Build

To run a Virtual Machine for easy compiling on OSX or Windows, download and install [Vagrant](https://www.vagrantup.com/) and [Virtualbox](https://www.virtualbox.org/wiki/Downloads)

Then from the terminal or Command prompt:
```
vagrant init munsailbot/ubuntu; vagrant up --provider virtualbox; vagrant ssh
```

`Username: vagrant`
`Password: vagrant`

This will install and launch a build of Ubuntu with all project dependencies which can be used to easily compile and share files between the host and VM. Any changes made in ```/vagrant``` of the Ubuntu VM is mirrored in the host OS folder the initial vagrant command was executed in. 

To compile, simply type ```buildsb```.

```exit``` to leave VM
```vagrant halt``` to shut down VM
```vagrant up``` to mount VM
```vagrant ssh``` to enter VM from terminal