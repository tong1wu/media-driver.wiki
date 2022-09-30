ACM and ATS-M kernel is under upstreaming so the building steps are slightly different with upstream kernel. Please follow up below introduction for ACM and ATS-M environment setup.

# Environment Preparation

Ubuntu 18.04+ requires additional packages:
```bash
$ sudo apt-get install dkms debhelper devscripts build-essential gawk libncurses5-dev flex bison gcc make git exuberant-ctags bc libssl-dev
```

# Build and install kernel

Current media-driver was verified against[intel_gpu_i915_backports](https://github.com/intel-gpu/intel-gpu-i915-backports). Follow below steps to setup kernel and gpu-firmware

* Clone the repo and checkout to ubuntu/main branch

```bash
$ git clone https://github.com/intel-gpu/intel-gpu-i915-backports.git
$ git checkout ubuntu/main
```
* Follow the [README](https://github.com/intel-gpu/intel-gpu-i915-backports/tree/ubuntu/main) to download the DKMS and correlated Kernel version
* Download and load firmware follwoing [Build-Kernel-From-Source-Code](https://github.com/intel/media-driver/wiki/Build-Kernel-from-source-code), but the firmware should be downloaded from [intel-gpu-firmware](https://github.com/intel-gpu/intel-gpu-firmware)
* Follow the README from [intel-gpu-firmware](https://github.com/intel-gpu/intel-gpu-firmware) to download and load the firmware.
* On DG2 you need to add additional parameters (enable_guc=2) in kernel boot command.
```bash
$ sudo vim /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="net.ifnames=0 biosdevname=0 console=ttyS0,115200n8 console=tty1 ignore_loglevel i915.enable_guc=2"

$ sudo updata-grub
$ sudo reboot
```
* Follow [Build-Kernel-From-Source-Code](https://github.com/intel/media-driver/wiki/Build-Kernel-from-source-code) to check the GuC/HuC status.

# Build and install media-driver, libva, gmmlib, OneVPL, FFmpeg in one script

* Set environment variable by creating env.sh. NOTE: You can change the USER and git config variables by yourself.
 ```bash
$ touch env.sh
#!/bin/bash
USER="gta"
W_HOME="/home/${USER}"

export ROOT_INSTALL_DIR=/home/${USER}/media-env/media/build
mkdir -p $ROOT_INSTALL_DIR
export SRC_DIR=/home/${USER}/media-env/media/src
mkdir -p $SRC_DIR
export PKG_CONFIG_PATH=$ROOT_INSTALL_DIR/lib/pkgconfig/:$ROOT_INSTALL_DIR/lib/x86_64-linux-gnu/pkgconfig:$PKG_CONFIG_PATH
export LD_LIBRARY_PATH=$ROOT_INSTALL_DIR/lib:$ROOT_INSTALL_DIR/lib/mfx/:$ROOT_INSTALL_DIR/lib/xorg/:$ROOT_INSTALL_DIR/lib/x86_64-linux-gnu:/usr/local/lib:$LD_LIBRARY_PATH
export PATH=$ROOT_INSTALL_DIR/bin:$PATH
export LIBVA_DRIVER_NAME=iHD
export LIBVA_DRIVERS_PATH=$ROOT_INSTALL_DIR/lib/dri

$ source env.sh
```
* Build and install the component in one script
   ```bash
   $ cd ~
   $ touch build_install.sh
   #!/bin/bash
    USER="gta"
    W_HOME="/home/${USER}"
    SOFTWARE_DIR="${W_HOME}/media-env"
    MEDIA_DIR="${SOFTWARE_DIR}/media"
    MEDIA_SRC_DIR="${MEDIA_DIR}/src"

    build_dir()
    {
        if [ ! -d "$SOFTWARE_DIR" ]; then
            mkdir -p "$SOFTWARE_DIR"
        fi

        if [ ! -d "$MEDIA_DIR" ]; then
            mkdir -p "$MEDIA_DIR"
        fi

        if [ ! -d "$MEDIA_SRC_DIR" ]; then
            mkdir -p "$MEDIA_SRC_DIR"
        fi
    }
    build_media_prerequest()
    {
        sudo apt-get install -y cifs-utils autoconf libtool libdrm-dev yasm libghc-x11-dev libxmuu-dev libxfixes-dev libxcb-glx0-dev libgegl-dev libegl1-mesa-dev
        sudo apt-get install -y git xutils-dev libpciaccess-dev xserver-xorg-dev cmake xutils-dev
        sudo apt-get install -y libv4l-dev python2
        sudo apt-get install -y libasound2-dev
        sudo apt-get install -y libsdl2-dev meson ninja-build libx265-dev libx264-dev libde265*
        sudo apt-get install gudev*

    }
    build_libva()
    {
        echo "*********************************************libva*********************************************"
        cd ${MEDIA_SRC_DIR}
        if [ ! -d "${MEDIA_SRC_DIR}/libva" ]; then
            git clone https://github.com/intel/libva.git libva
        fi
        cd ${MEDIA_SRC_DIR}/libva
        git clean -dfx
        git pull
        ./autogen.sh --prefix=$ROOT_INSTALL_DIR
        make -j16 && make install
    }
    build_libva_utils()
    {
        echo "*********************************************libva-utils****************************************"
        cd ${MEDIA_SRC_DIR}
        if [ ! -d "${MEDIA_SRC_DIR}/libva-utils" ]; then
            git clone https://github.com/intel/libva-utils.git libva-utils
        fi
        cd ${MEDIA_SRC_DIR}/libva-utils
        git clean -dfx
        git pull
        ./autogen.sh --prefix=$ROOT_INSTALL_DIR --enable-tests
        make -j16 && make install
    }
    build_gmmlib()
    {
        echo "***************************************gmmlib**********************************"
        cd ${MEDIA_SRC_DIR}
        if [ ! -d "${MEDIA_SRC_DIR}/gmmlib" ]; then
            git clone https://github.com/intel/gmmlib gmmlib
        fi
        cd ${MEDIA_SRC_DIR}/gmmlib
        git clean -dfx
        git pull
        mkdir -p build && cd build
        cmake $MEDIA_SRC_DIR/gmmlib -DCMAKE_INSTALL_PREFIX=$ROOT_INSTALL_DIR
        make -j16 && make install
    }
    build_media_driver()
    {
        echo "*********************************************media-driver*******************************************"
        cd ${MEDIA_SRC_DIR}
        if [ ! -d "${MEDIA_SRC_DIR}/media-driver" ]; then
            git clone https://github.com/intel/media-driver media-driver
        fi
        cd ${MEDIA_SRC_DIR}/media-driver
        git clean -dfx
        git pull
        mkdir -p build && cd build
        cmake $MEDIA_SRC_DIR/media-driver -DCMAKE_INSTALL_PREFIX=$ROOT_INSTALL_DIR -DENABLE_PRODUCTION_KMD=ON
        make -j16 && make install
    }
    build_vpl_dispatcher()
    {
        echo "*****************************************vpl_dispatcher******************************************************"
        cd ${MEDIA_SRC_DIR}
        if [ ! -d "${MEDIA_SRC_DIR}/vpl_dispatcher" ]; then
            git clone https://github.com/oneapi-src/oneVPL.git vpl_dispatcher
        fi
        cd ${MEDIA_SRC_DIR}/vpl_dispatcher
        git clean -dfx
        git pull
        mkdir -p build && cd build
        cmake  $MEDIA_SRC_DIR/vpl_dispatcher -DCMAKE_INSTALL_PREFIX=$ROOT_INSTALL_DIR
        cmake --build . --config Release --target install
    }
    build_vpl_runtime()
    {
        echo "*****************************************vpl_runtime******************************************************"
        cd ${MEDIA_SRC_DIR}
        if [ ! -d "${MEDIA_SRC_DIR}/vpl_runtime" ]; then
            git clone -b main https://github.com/oneapi-src/oneVPL-intel-gpu.git vpl_runtime
        fi
        cd ${MEDIA_SRC_DIR}/vpl_runtime
        git clean -dfx
        git pull

        mkdir -p build && cd build
        cmake $MEDIA_SRC_DIR/vpl_runtime -DCMAKE_INSTALL_PREFIX=$ROOT_INSTALL_DIR
        make -j8 && make install
    }
    build_ffmpeg()
    {
        echo "*********************************************ffmpeg-qsv*************************************************"
        cd ${MEDIA_SRC_DIR}
        if [ ! -d "${MEDIA_SRC_DIR}/cartwheel-ffmpeg" ]; then
            git clone https://github.com/intel-media-ci/cartwheel-ffmpeg --recursive cartwheel-ffmpeg
        fi
        git pull
        git submodule update --init --recursive
        cd ${MEDIA_SRC_DIR}/cartwheel-ffmpeg/ffmpeg
        git clean -dfx
        git config --global user.name "username"
        git config --global user.email "user@email"
        git am ../patches/*.patch
        ./configure --prefix=$ROOT_INSTALL_DIR --enable-shared --enable-vaapi --enable-libvpl --enable-gpl --enable-libx264 --enable-libx265
        make -j16 && make install
    }



    build_dir
    build_media_prerequest
    build_libva
    build_libva_utils
    build_gmmlib
    build_media_driver
    build_vpl_dispatcher
    build_vpl_runtime
    build_ffmpeg

    $ sh ./build_install.sh
   ```
   # Examples
   ## Encode-only
   Check supported qsv decoder list
   ```bash
    ffmpeg -encoders|grep qsv
    ```
    Check private option list of h264 encoder
    ```bash
    ffmpeg -h encoder=h264_qsv
    ```
    Encode a 1080p raw yuv input as H264 with 5Mbps using VBR mode
    ```bash
    ffmpeg -init_hw_device qsv=hw -filter_hw_device hw -f rawvideo -pix_fmt yuv420p -s:v 1920x1080 -i input.yuv -vf hwupload=extra_hw_frames=64,format=qsv -c:v h264_qsv -b:v 5M output.mp4
    ```
    Encode a 1080p p010le raw yuv input as HEVC main10 profile (supported since Kaby Lake platform)
    ```bash
    ffmpeg -init_hw_device qsv=hw -filter_hw_device hw -v verbose -f rawvideo -video_size 1920x1080 -pix_fmt p010le -i input.yuv -an -vf 'hwupload=extra_hw_frames=64,format=qsv' -c:v hevc_qsv -profile:v main10 output.mp4
    ```
    ## Transcode
    Software decode + h264 qsv encode with 5Mbps using CBR mode
    ```bash
    ffmpeg -init_hw_device qsv=hw -filter_hw_device hw -i input.mp4 -vf hwupload=extra_hw_frames=64,format=qsv -c:v h264_qsv -b:v 5M -maxrate 5M output.mp4
    ```
    Software decode + h264 qsv encode with CQP mode
    ```bash
    ffmpeg -init_hw_device qsv=hw -filter_hw_device hw -i input.mp4 -vf hwupload=extra_hw_frames=64,format=qsv -c:v h264_qsv -q 25 output.mp4
    ```
    H264 qsv decode + h264 qsv encode with 5Mbps using VBR && Look_ahead mode (look_ahead may not be supported on some platforms)
    ```bash
    ffmpeg -hwaccel qsv -c:v h264_qsv -i input.mp4 -c:v h264_qsv -b:v 5M -look_ahead 1 output.mp4
    ```
    As previous, but use ICQ mode (which is similar to crf mode of x264)
    ```bash
    ffmpeg -hwaccel qsv -c:v h264_qsv -i input.mp4 -c:v h264_qsv -global_quality 25 output.mp4
    ```
    As previous, but use ICQ && Look_ahead mode
    ```bash
    ffmpeg -hwaccel qsv -c:v h264_qsv -i input.mp4 -c:v h264_qsv -global_quality 25 -look_ahead 1 output.mp4
    ```
    Hevc qsv decode + qsv scaling to 1080p@60fps + h264 qsv encode
    ```bash
    ffmpeg -hwaccel qsv -c:v hevc_qsv -i input.mp4 -vf 'vpp_qsv=framerate=60,scale_qsv=w=1920:h=1080' -c:v h264_qsv output.mp4
    ```
    Hevc qsv decode + qsv scaling to 1080p@60fps and color space convert from nv12 to rgb32 + output as sdl
    ```bash
    ffmpeg -hwaccel qsv -c:v hevc_qsv -i input.mp4 -vf 'vpp_qsv=framerate=60,scale_qsv=w=1920:h=1080:format=rgb32,hwdownload,format=rgb32' -f sdl -
    ```
    1:N transcoding: (MFE will be enabled by default if MSDK can support it)
    ```bash
    ffmpeg -hwaccel qsv -c:v h264_qsv -i input.mp4 \
            -filter_complex "split=2[s1][s2]; [s1]scale_qsv=1280:720[o1];[s2]scale_qsv=960:540[o2]" \
            -map [o1] -c:v h264_qsv -b:v 3200k 3200a.mp4 \
            -map [o2] -c:v h264_qsv -b:v 1750k 1750a.264
    ```
    M:N transcoding
    ```bash
    ffmpeg -hwaccel qsv -c:v h264_qsv -i input1.mp4 -hwaccel qsv -c:v h264_qsv -i input2.mp4 \
        -filter_complex '[0:v]split=2[out1][out2],[1:v]split=2[out3][out4]' \
        -map '[out1]' -c:v h264_qsv output1.mp4 -map '[out2]' -c:v h264_qsv output2.mp4 \
        -map '[out3]' -c:v h264_qsv output3.mp4 -map '[out4]' -c:v h264_qsv output4.mp4
    ```
    -qsv_device is an qsv customized option can be used to specify a hardware device and avoid the default device initialization failure when multiple devices usable (eg: an Intel integrated GPU and an AMD/Nvidia discrete graphics card). One example on Linux (more details please see [​https://trac.ffmpeg.org/ticket/7649](​https://trac.ffmpeg.org/ticket/7649))
    ```bash
    ffmpeg -hwaccel qsv -qsv_device /dev/dri/renderD128 -c:v h264_qsv -i input.mp4 -c:v h264_qsv output.mp4
    ```
    ## Hybrid transcode
    It is also possible to use "vaapi decode + vaapi scaling + qsv encode" (available on Linux platform)
    ```bash
    ffmpeg -hwaccel vaapi -hwaccel_output_format vaapi -i input.mp4 -vf 'scale_vaapi=1280:720,hwmap=derive_device=qsv,format=qsv' -c:v h264_qsv output.mp4
    ```
    Or use "dxva decode + qsv scaling + qsv encode" (available on Windows)
    ```bash
    ffmpeg -hwaccel dxva2 -hwaccel_output_format dxva2_vld -i input.mp4 -vf 'hwmap=derive_device=qsv,format=qsv,scale_qsv=w=1280:h=720' -c:v h264_qsv output.mp4
    ```

