This is just a little help to get a WebRTC build update.

# Windows
## Prerequisities
See [the WebRTC build help](https://webrtc.org/native-code/development/) for the prerequisites. You may have to run `gclient sync` in the src directory.

## Building
```
pushd src
gclient sync
gn gen out/Release_x86 --args="target_cpu=\"x86\" symbol_level=0 is_debug=false"
gn gen out/Release_x64 --args="target_cpu=\"x64\" symbol_level=0 is_debug=false"
popd
```

## Packaging
```
pushd src
7z a -y -t7z -m0=lzma2 -mx=9 -mmt1 -aoa -mfb=64 -md=32m -ms=on "../webrtc-windows.7z" out api audio base call common_audio common_video data logging media modules p2p pc resources rtc_base rtc_tools
popd
```