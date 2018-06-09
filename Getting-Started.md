Nebula was builded passing with gcc6.4 on centos6.5(upgrade binutils to 2.22 or later) and centos7.4, and build passing with [Travis CI](https://travis-ci.org/Bwar/Nebula). See [Nebula/.travis.yml](https://github.com/Bwar/Nebula/blob/master/.travis.yml) for a build script. If you want to complete the build on your local machine, copy and execute the following code:
```bash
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
```
Get libnebula.so after compiling and you can develop services based on the nebula framework. Building a cluster based on Nebula can start testing and application faster.