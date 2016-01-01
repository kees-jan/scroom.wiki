* Create the container

        DIST=raring
        NAME=$DIST
        ME=kees-jan
        CONTAINER_ROOT=/disks/virt
        cd $CONTAINER_ROOT
        sudo mkdir $NAME
        sudo cp /etc/lxc/lxc.conf $NAME/config
        sudo /usr/lib/lxc/templates/lxc-ubuntu -p $CONTAINER_ROOT/$NAME -n $NAME -r $DIST -b $ME
        sudo lxc-create -n $NAME -f $NAME/config
        sudo lxc-start -n $NAME

* For vivid and later, replace the appropriate lines with

        sudo cp /etc/lxc/default.conf $NAME/config
        sudo /usr/share/lxc/templates/lxc-ubuntu -p $CONTAINER_ROOT/$NAME -n $NAME -r $DIST -b $ME
        sudo lxc-start -F -n $NAME

* You will now be shown a login screen. Log in as $ME

        sudo apt-get update
        sudo apt-get install openssh-server gnome-terminal software-properties-common emacs autoconf automake libtool libboost-test-dev language-pack-nl git xauth language-pack-en default-jre ccache
        sudo add-apt-repository ppa:kees-jan.dijkzeul/scroom
        sudo emacs /etc/apt/sources.list.d/kees-jan_dijkzeul-scroom-raring.list # add src packages
        sudo apt-get update
        sudo apt-get build-dep scroom

* That should pretty much be it. You could now try a build

        cd /tmp
        git clone https://github.com/kees-jan/scroom.git
        cd scroom
        autoreconf -i
        ./configure
        make -j check
        cd ..
        rm -rf scroom

* As a last step, I'd like to attach the new container to my Jenkins instance

        sudo adduser jenkins
        sudo passwd -l jenkins
        sudo install -d -o jenkins -g jenkins -m 0700 ~jenkins/.ssh 
        echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDigTr28HmUeN/M8ARzXbmxbBIsfucZ6LL00ucLD1M3Tcwq0bQ6FG58r02cwElqLw/3EvfkucOPxxJJygM1qAszPgl6+B99CxeHy3AOZzFXPP6h2VqaOe1yY2gXwZrbLcDFAJfR+RaEHtUFW9wsdU3JxbzL3r5amaxQpCV0vK0KR52XLALdQHJ1nmiNmFk1/OiAGdhyh/TWqZz8ZUcxgV2OdlPbkWo4EvIs3WdfTVs6PoW3ioidoRbA413994tGmUoeM/V3NVrQzu8eVNYeWnWsx/49fmTlav3ximALHpunpnjfV57GHpinINJD+F4fyASv4TktslzJ7rnwQ4+lNx0L jenkins@buddy" > /tmp/jenkins-public-key
        sudo install -o jenkins -g jenkins -m 0700 /tmp/jenkins-public-key ~jenkins/.ssh/authorized_keys

    - Start container automatically. Back on the host:

            cd /etc/lxc/auto
            sudo ln -s $CONTAINER_ROOT/$NAME/config $NAME.conf

    - Add $NAME to Jenkins
    - Add $NAME to scroom build
    - Add $NAME to cleanup-install