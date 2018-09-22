
1. clone
```
git clone https://github.com/vim/vim.git 
```

2. modify `src/Makefile` to support python

```
cd vim
vi src/Makefile
# uncomment your python options (**CHECK the right python version number you will use (python3.6 for me )!**), save 
# if you uncomment python2 and python3 options you may get some unexpected error message when you compile *.py with vim (use python-mode plugin).

#CONF_OPT_PYTHON = --enable-pythoninterp                                                                                                                                                                           
#CONF_OPT_PYTHON = --enable-pythoninterp --with-python-command=python2.7
#CONF_OPT_PYTHON = --enable-pythoninterp=dynamic
CONF_OPT_PYTHON3 = --enable-python3interp
CONF_OPT_PYTHON3 = --enable-python3interp --with-python3-command=python3.6
CONF_OPT_PYTHON3 = --enable-python3interp=dynamic

```

3. compile or recompile `vim`

```
make distclean # if you compile vim before

make -j $(proc)  
sudo make install


ln -s /usr/local/bin/vim /usr/local/bin/vi  ## if you wanna use vi command for short , you also can use `alias`


```
