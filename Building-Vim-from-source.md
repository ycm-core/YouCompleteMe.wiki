Compiling Vim from source is actually not that difficult. Here's what you should do:

1.  First, install all the prerequisite libraries, including Mercurial. For a Debian-like Linux distribution like Ubuntu, that would be the following:

        sudo apt-get install libncurses5-dev libgnome2-dev libgnomeui-dev \
        libgtk2.0-dev libatk1.0-dev libbonoboui2-dev \
        libcairo2-dev libx11-dev libxpm-dev libxt-dev python-dev ruby-dev mercurial vim

2. Once everything is installed, getting the source is easy:

        cd ~
        hg clone https://code.google.com/p/vim/
        cd vim
        ./configure --with-features=huge \
                    --enable-rubyinterp \
                    --enable-pythoninterp \
                    --enable-perlinterp \
                    --enable-gui=gtk2 --enable-cscope --prefix=/usr
        make VIMRUNTIMEDIR=/usr/share/vim/vim73

**If you don't get gvim working (on ubuntu 12.04.1 LTS), try changing `--enable-gui=gtk2` to `--enable-gui=gnome2`**

**If you don't get python working add to configure
`--with-python-config-dir=/usr/lib/python2.7/config-x86_64-linux-gnu/ \`**

These `configure` and `make` calls assume a Debian-like distro where Vim's runtime files directory is placed in `/usr/share/vim/vim73/`, which is not Vim's default. Same thing goes for `--prefix=/usr` in the `configure` call. Those values may need to be different with a Linux distro that is not based on Debian. In such a case, try to remove the `--prefix` variable in the `configure` call and the `VIMRUNTIMEDIR` in the `make` call (in other words, go with the defaults).

If you get stuck, here's some [other useful information on building Vim](http://vim.wikia.com/wiki/Building_Vim).

After you've built Vim, just dump the resulting binary (it's `~/vim/src/vim` in the above example) somewhere on your PATH before the system one. For instance, put it in `~/bin` and then prepend that to your `$PATH` variable in your `.bashrc` with `export PATH=$HOME/bin:$PATH`. 

If you also invoke Vim through some of its other names like `gvim`, `gvimdiff`, `vimdiff`, `vi` etc, then just create symlinks in `~/bin` to `vim`. For instance, run `ln -s ~/bin/vim ~/bin/gvim` to make sure that calling `gvim` executes your new Vim binary.

Double check that you are in fact running the new Vim binary by looking at the output of `vim --version`.