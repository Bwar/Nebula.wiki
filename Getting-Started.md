Nebula在centos6.5（需升级binutils到2.22之后版本）和centos7.4上用gcc6.4编译通过，并且使用[Travis CI](https://travis-ci.org/Bwar/Nebula)构建通过。构建脚本见[Nebula/.travis.yml](https://github.com/Bwar/Nebula/blob/master/.travis.yml)。如果想在本机上完成开始构建，把下面代码拷贝并执行即可：
`
mkdir BuildNebula
cd BuildNebula
export WORK_PATH=\`pwd\`
mkdir NebulaDepend NebulaDependBuild
cd NebulaDependBuild
git clone https://github.com/google/protobuf.git protobuf
cd protobuf
./autogen.sh
./configure --prefix=${WORK_PATH}/NebulaDepend
make
make install
cd ..
git clone https://github.com/kindy/libev.git libev
cd libev/src
chmod u+x autogen.sh
./autogen.sh
./configure --prefix=${WORK_PATH}/NebulaDepend
make
make install
cd ../../
git clone https://github.com/redis/hiredis.git hiredis
cd hiredis
make
mkdir ../../NebulaDepend/include/hiredis
cp -r adapters *.h ../../NebulaDepend/include/hiredis/
cp libhiredis.so ../../NebulaDepend/lib/
cd ..
wget https://github.com/weidai11/cryptopp/archive/CRYPTOPP_6_0_0.tar.gz
tar -zxvf CRYPTOPP_6_0_0.tar.gz
cd cryptopp-CRYPTOPP_6_0_0
make libcryptopp.so
mkdir ../../NebulaDepend/include/cryptopp
cp *.h ../../NebulaDepend/include/cryptopp/
cp libcryptopp.so ../../NebulaDepend/lib/
cd ..

cd ..
git clone https://github.com/Bwar/Nebula.git Nebula
mkdir Nebula/include
mkdir Nebula/lib
cd Nebula/proto
${WORK_PATH}/NebulaDepend/bin/protoc *.proto --cpp_out=../src/pb
cd ../src
make
`
编译完成后得到libnebula.so，即可基于nebula框架开发服务。基于Nebula搭建集群能更快地开始测试和应用。