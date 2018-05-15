windows7 vm:
* vagrant box add windows7 file:///home/sbna/Software/Devel/rcm/vm/win7.box


CI machine setup:
* sudo apt-get update
* sudo apt-get install -y default-jre
* wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
* sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
* sudo apt-get update
* sudo apt-get install -y jenkins

qemu:
* http://www.linuxdesk.com/2017/03/install-qemu-img-on-ubuntu-1604.html
* https://docs.openstack.org/image-guide/convert-images.html
* https://docs.fedoraproject.org/quick-docs/en-US/creating-windows-virtual-machines-using-virtio-drivers.html
