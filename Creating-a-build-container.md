    DIST=raring
    HOST=$DIST
    ME=kees-jan
    CONTAINER_ROOT=/disks/virt
    cd $CONTAINER_ROOT
    sudo mkdir $HOST
    sudo cp /etc/lxc/lxc.conf $HOST/config
    sudo /usr/lib/lxc/templates/lxc-ubuntu -p $CONTAINER_ROOT/$HOST -n $HOST -r $DIST -b $ME
    sudo lxc-create -n $HOST -f $HOST/config
    sudo lxc-start -n $HOST

You will now be shown a login screen. Log in as $ME

  sudo apt-get update
  sudo apt-get install openssh-server gnome-terminal software-properties-common emacs autoconf automake libtool libboost-test-dev language-pack-nl git xauth language-pack-en default-jre
  sudo add-apt-repository ppa:kees-jan.dijkzeul/scroom
  sudo emacs /etc/apt/sources.list.d/kees-jan_dijkzeul-scroom-raring.list # add src packages
  sudo apt-get update
  sudo apt-get build-dep scroom

That should pretty much be it. You could now try a build

  cd /tmp
  git clone https://github.com/kees-jan/scroom.git
  cd scroom
  autoreconf -i
  ./configure
  make -k -j check
  cd ..
  rm -rf scroom
