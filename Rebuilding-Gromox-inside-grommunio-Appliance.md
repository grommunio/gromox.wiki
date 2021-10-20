Dependency download
===================

When the grommunio repository is known to zypper, one can request to install the dependencies of the SRPM, which conveniently brings in everything that was used to build Gromox in the first place. By extension, the same mechanism can be used for libexmdbpp or other components.

.. code-block::

 # zypper si -d gromox libexmdbpp
 Loading repository data...
 Reading installed packages...
 Resolving package dependencies...

 The following 62 NEW packages are going to be installed:
   autoconf automake binutils cmake cmake-full cpp cpp7 gcc gcc-c++ gcc7 gcc7-c++
   glibc-devel jsoncpp-devel libHX-devel libarchive13 libasan4 libatomic1
   libcilkrts5 libctf-nobfd0 libctf0 libgomp1 libgumbo-devel libisl15 libitm1
   liblsan0 libmariadb-devel libmpc3 libmpx2 libmpxwrappers2 libopenssl-1_1-devel
   libpcre2-16-0 libpcre2-32-0 libpcre2-posix2 libpff-devel librhash0
   libstdc++-devel libstdc++6-devel-gcc7 libtool libtsan0 libubsan0
   libxcrypt-devel libxml2-devel libxml2-tools linux-glibc-devel m4 make
   ncurses-devel openldap2-devel pam-devel pcre2-devel php7-devel php7-pear
   php7-pecl python-pybind11-common-devel python3-devel python3-pybind11
   python3-pybind11-devel readline-devel sqlite3-devel tack xz-devel zlib-devel

 The following package is going to be upgraded:
   libsqlite3-0

 1 package to upgrade, 62 new.
 Overall download size: 70.8 MiB. Already cached: 0 B. After the operation,
 additional 284.5 MiB will be used.
 Continue? [y/n/v/...? shows all options] (y): 


Source download
===============

.. code-block:: c

 zypper in git
 git clone https://github.com/gromox/gromox


Running just-built version from source checkout
==============================================

In case you did download and built it as root (by no means recommended, but whatever), remember to ``chmod a+x /root``, since that directory is often 0700 instead of the more usual 0711 of /home subdirs. Programs switch to unprivileged mode but still need to find their plugins (which in this specific case are in e.g. ``/root/gromox/.libs``). Note that data files are _not_ read from the checkout; the original programs in ``/usr/libexec/gromox`` as well as the just-built version behave the same and scan the same set of directories… which is just the space below ``/usr/share/gromox`` by default. To test updates to data files, they will have to be copied from the checkout to /usr; else, one can run with an alternate config, e.g.

.. code-block::

 cp /etc/gromox/http.cfg http.cfg
 echo data_file_path=/root/gromox/data >>http.cfg
 ./http -c http.cfg
