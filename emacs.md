## rtags compile
```
cmake -DLIBCLANG_LLVM_CONFIG_EXECUTABLE=/path/to/llvm-config ..
```

## rtags generating

```
 rdm --isystem /home/weijie.tong/llvm/include/c++/v1/ --isystem /home/weijie.tong/llvm/lib/clang/6.0.1/include &
```

```
 cmake -DCMAKE_INSTALL_RPATH_USE_LINK_PATH=ON -DLIBCLANG_INCLUDE_DIR=/home/weijie.tong/llvm/include  -DLIBCLANG_LIBRARY=/home/weijie.tong/llvm/lib/libclang.so.6 -DCMAKE_INSTALL_PREFIX\=/home/weijie.tong/.emacs.d/irony/  /home/weijie.tong/.emacs.d/elpa/irony-20181030.834/server && cmake --build . --use-stderr --config Release --target install
```
