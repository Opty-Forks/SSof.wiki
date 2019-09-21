__Never run potential malicious content in your machine. You must install a VM as a basic form of sandboxing.__

In order to do the challenges for this course you must have a Virtual Machine with the appropriate tools installed. __You can use your own VM__, or use the one we provide you [here (4GB)](https://storage.ssof.rnl.tecnico.ulisboa.pt/ubuntu_ssof.ova).

    SHA1SUM: 391a9de81f4c8a4f729a8380a9edddc340b8a8eb

It is a Ubuntu 18.04.1 VM and we hope you have everything you need for this course in there. It was created for the school year 2018/19 so the first thing to do after importing it is

    sudo apt update; sudo apt upgrade

## 1. Importing a VM to Virtual Box or VMware Fusion

- How [to import an existing VM into VirtualBox](https://docs.oracle.com/cd/E26217_01/E26796/html/qs-import-vm.html)
- How [to import an existing VM into VMware Fusion](https://pubs.vmware.com/fusion-5/index.jsp?topic=%2Fcom.vmware.fusion.help.doc%2FGUID-275EF202-CF74-43BF-A9E9-351488E16030.html)

## 2. Login details for the VM

__Do not forget to change the passwd!__

    user: Ssof
    passwd: ssof

## 3. Installed Tools

### Web

- firefox (with proxy switcher)
- chrome
- curl
- python module 'requests'
- burp suite
- burp suite certificate installed in firefox
- OWASP ZAP (an open source alternative to Burp Suite)

### Reverse and pwn

- IDA freeware
- radare2
- Cutter (radare2 GUI)
- gdb
- pwndbg (gdb plugin)
- python module `pwntools`
- ROPGadget

### Other

- vscode
- vim
- git
- python
- python-pip
