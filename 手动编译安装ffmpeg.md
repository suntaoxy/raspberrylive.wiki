安装ffmpeg和解码器
先安装解码器（注意要一句一句执行……）

sudo git clone git://git.videolan.org/x264

cd x264

sudo ./configure --host=arm-unknown-linux-gnueabi --enable-static --disable-opencl

make

sudo make install

cd ..

rm -rf x264


再安装ffmpeg（一句一句执行……）

sudo git clone git://source.ffmpeg.org/ffmpeg.git

cd ffmpeg

sudo ./configure --arch=armel --target-os=linux --enable-gpl --enable-libx264 --enable-nonfree

make

sudo make install

cd ..

rm -rf ffmpeg
