Build protobuf for Android in GNU/Linux:

 - `wget -qO- https://github.com/protocolbuffers/protobuf/releases/download/v3.6.1/protobuf-cpp-3.6.1.tar.gz | tar xzf - -C /tmp/`
 - `mkdir -p /tmp/protobuf-3.6.1/build`
 - `cd /tmp/protobuf-3.6.1/build ; cmake -Dprotobuf_BUILD_SHARED_LIBS=ON -Dprotobuf_BUILD_TESTS=OFF -Dprotobuf_BUILD_PROTOC_BINARIES=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=${ANDROID_NDK_ROOT}/build/cmake/android.toolchain.cmake -DCMAKE_INSTALL_PREFIX=/opt/protobuf-android -DANDROID_NDK=${ANDROID_NDK_ROOT} -DANDROID_TOOLCHAIN=clang -DANDROID_ABI=armeabi-v7a -DANDROID_NATIVE_API_LEVEL=21 -DANDROID_STL=c++_shared -DANDROID_LINKER_FLAGS="-landroid -llog" -DANDROID_CPP_FEATURES="rtti exceptions" ../cmake`
 - `cmake --build . --target all -j $(nproc)`
 - `sudo cmake --build . --target install`
 - `rm -rf /tmp/protobuf-3.6.1/build`
 - `mkdir -p /tmp/protobuf-3.6.1/build`
 - `cd /tmp/protobuf-3.6.1/build; cmake -Dprotobuf_BUILD_SHARED_LIBS=OFF -Dprotobuf_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=Release ../cmake`
 - `cmake --build . --target all -j $(nproc)`
 - `sudo cp -p protoc /opt/protobuf-android/bin`
