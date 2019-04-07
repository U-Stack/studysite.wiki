snort 学习

安装
Installing the Snort Pre-Requisites:
Snort has four main pre-requisites:
pcap (libpcap-dev)
PCRE (libpcre3-dev)
libdnet (libdumbnet-dev)
DAQ (Data AcQuisition library)

#apt-get install -y libpcap-dev libpcre3-dev libdumbnet-dev

The Snort DAQ (Data AcQuisition library)has a few pre-requisites that need to be installed:
#apt-get install -y bison flex

Download and install the latest version of DAQ from the Snort website:
wget https://snort.org/downloads/snort/daq-2.0.6.tar.gz 
tar -xvzf daq-2.0.6.tar.gz 
cd daq-2.0.6 
./configure 
make 
make install

one additional required pre-requisite that needs to be installed 
that is not mentioned in the documentation: zlibg which is a compression library.
#apt-get install -y zlib1g-dev 

four optional libraries that improves fuctionality:
liblzma-dev three of which provide decompression of swf ﬁles (adobe ﬂash), openssl, and libssl-dev which both provide SHA and MD5 ﬁle signatures:
#apt-get install -y liblzma-dev openssl libssl-dev

development libraries for Nghttp2: a HTTP/2 C Library which implements the HPAC header compression algorithm. 
#apt-get install -y libnghttp2-dev

finaly download the Snort source tarball, compile, and then install
#wget https://snort.org/downloads/snort/snort-2.9.9.0.tar.gz 
#tar -xvzf snort-2.9.9.0.tar.gz
#cd snort-2.9.9.0 
#./configure --enable-sourcefire 
#make 
#make install

Run the following command to update shared libraries (you’ll get an error when you try to run Snort if you skip this step):
#ldconfig
 Place a symlink to the Snort binary in /usr/sbin:
#ln -s /usr/local/bin/snort /usr/sbin/snort
安装完成

可以配置snort输出二进制格式的事件到一个目录，使用Barnyard2异步的读取事件插入到 MySQL database
First install the Barnyard2 pre-requisites:
#apt-get install -y mysql-server mysql-client  default-libmysqlclient-dev mysql-client autoconf libtool

Now download and install Barnyard2 2.1.14：
wget https://github.com/firnsy/barnyard2/archive/master.tar.gz -O barnyard2-Master.tar.gz
tar zxvf barnyard2-Master.tar.gz 
cd barnyard2-master 
autoreconf -fvi -I ./m4

Create a soft link from dnet.h to dubmnet.h：
ln -s /usr/include/dumbnet.h /usr/include/dnet.h 
ldconfig

install to the correct MySQL library, use the uname -m command (i686 is the same here as i386):
# Choose ONE of these two commands to run
./configure --with-mysql --with-mysql-libraries=/usr/lib/x86_64-linux-gnu 
./configure --with-mysql --with-mysql-libraries=/usr/lib/i386-linux-gnu

Now complete the build and install Barnyard2 to /usr/local/bin/barnyard2:
make 
make install