This is just a little help to get a WebRTC build update.

# Windows
## Prerequisities
See [the WebRTC build help](https://webrtc.org/native-code/development/) for the prerequisites. You may have to run `gclient sync` in the src directory.

## Building
```
pushd src
CALL gclient sync
CALL gn gen out/Debug_x86 --args="rtc_include_tests=false rtc_use_h264=true target_cpu=\"x86\" symbol_level=2 is_debug=true"
CALL gn gen out/Debug_x64 --args="rtc_include_tests=false rtc_use_h264=true target_cpu=\"x64\" symbol_level=2 is_debug=true"
CALL gn gen out/Release_x86 --args="rtc_include_tests=false rtc_use_h264=true target_cpu=\"x86\" symbol_level=0 is_debug=false"
CALL gn gen out/Release_x64 --args="rtc_include_tests=false rtc_use_h264=true target_cpu=\"x86\" symbol_level=0 is_debug=false"
START "32-Bit Debug" autoninja -C out/Debug_x86 webrtc
START "32-Bit Release" autoninja -C out/Release_x86 webrtc
START "64-Bit Debug" autoninja -C out/Debug_x64 webrtc
START "64-Bit Release" autoninja -C out/Release_x64 webrtc
popd
```

## Packaging
```
pushd src
7z a -y -t7z -m0=lzma2 -mx=9 -mmt16 -aoa -mfb=64 -md=32m -ms=on ..\..\webrtc-windows.7z api audio base call common_audio common_video logging media modules out p2p pc rtc_base rtc_tools sdk stats system_wrappers third_party/abseil-cpp third_party/libyuv third_party/boringssl/src/include video
popd
```