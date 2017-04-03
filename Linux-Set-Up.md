    sudo apt-get install nodejs
    sudo npm install -g react-native-cli
    sudo npm install -g yarn
    sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32z1 libbz2-1.0:i386
    sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
    wget -P /tmp/ https://dl.google.com/dl/android/studio/ide-zips/2.3.0.8/android-studio-ide-162.3764568-linux.zip
    sudo unzip /tmp/android-studio-ide-162.3764568-linux.zip -d /opt
    /opt/android-studio/bin/studio.sh
    sudo adduser `whoami` kvm
    sudo adduser `whoami` libvirtd
    sudo su - $USER