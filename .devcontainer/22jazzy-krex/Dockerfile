#FROM ubuntu:22.04
FROM nvidia/cuda:12.4.0-devel-ubuntu22.04

# Setup some basic things for the evironment
RUN echo 'debconf debconf/frontend select Noninteractive' | debconf-set-selections
RUN --mount=type=cache,target=/var/cache/apt \
    apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates               \
      ca-certificates-java          \
      ccache                        \
      git-lfs                       \
      krb5-user                     \
      locales                       \
      lsb-release                   \
      nano                          \
      software-properties-common    \
      sshfs                         \
      unzip                         \
      vim                           \
      wget                          \
 && locale-gen en_US en_US.UTF-8    \
 && update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 \
 && add-apt-repository universe \
 && rm -rf /var/lib/apt/lists/*

# convenience packages
RUN --mount=type=cache,target=/var/cache/apt \
    apt-get update \
 && apt-get install -y --no-install-recommends \
      cmake-curses-gui              \
      htop                          \
      juffed                        \
      locate                        \
      lxterminal                    \
      python3-pip                   \
      mesa-utils                    \
 && rm -rf /var/lib/apt/lists/*

# Required for packages that support ROS1 and ROS2 simultaneously
ENV LANG=en_US.UTF-8
ENV ROS_VERSION=2

## Add RTI, ROS repos and install a non-vulnerable RTI version
RUN --mount=type=cache,target=/var/cache/apt \
    wget https://packages.rti.com/deb/official/repo.key -O /usr/share/keyrings/rti-official-archive.gpg \
 && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/rti-official-archive.gpg] https://packages.rti.com/deb/official $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/rti.list \
 && wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O /usr/share/keyrings/ros-archive-keyring.gpg \
 && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/ros2.list \
 && apt-get update \
 && apt-mark hold rti-connext-dds-6.0.1 \
 && RTI_LICENSE_AGREEMENT_ACCEPTED=accepted apt-get install -y --no-install-recommends \
      rti-connext-dds-6.1.2

## https://docs.ros.org/en/jazzy/Installation/Alternatives/Ubuntu-Development-Setup.html#install-development-tools
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      python3-flake8-blind-except   \
      python3-flake8-class-newline  \
      python3-flake8-deprecated     \
      python3-mypy                  \
      python3-pip                   \
      python3-pytest                \
      python3-pytest-cov            \
      python3-pytest-mock           \
      python3-pytest-repeat         \
      python3-pytest-rerunfailures  \
      python3-pytest-runner         \
      python3-pytest-timeout        \
      ros-dev-tools

## https://docs.ros.org/en/jazzy/Installation/Alternatives/Ubuntu-Development-Setup.html#get-ros-2-code
# Install packages that would be installed by calling rosdep on the ros2 source dir first, then
# pull and build packages in the ros2.repos file. To get the set of packages to install, run
# rosdep interactively in the container.

## Install packages that would be installed by calling the rosdep command on our ros2 repos
#
# DO NOT INSTALL the following packages even if rosdep wants them:
#   libyaml-cpp-dev        # ubuntu 22.04 installs 0.7, jazzy wants 0.8 (vendor package)
#   liburdfdom-headers-dev # source package in is repos
#
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      acl                           \
      black                         \
      clang-format                  \
      clang-tidy                    \
      cppcheck                      \
      curl                          \
      google-mock                   \
      graphviz                      \
      libacl1-dev                   \
      libasio-dev                   \
      libassimp-dev                 \
      libbenchmark-dev              \
      libbullet-dev                 \
      libboost-python-dev           \
      libconsole-bridge-dev         \
      libcurl4-openssl-dev          \
      libeigen3-dev                 \
      libfreetype-dev               \
      libgeographic-dev             \
      libgl1-mesa-dev               \
      libglew-dev                   \
      libglu1-mesa-dev              \
      libgtest-dev                  \
      liblttng-ctl-dev              \
      liblttng-ust-dev              \
      liblz4-dev                    \
      libncurses-dev                \
      libopencv-dev                 \
      liborocos-kdl-dev             \
      libpcl-dev                    \
      libpyside2-dev                \
      libqt5opengl5                 \
      libqt5svg5                    \
      libqt5svg5-dev                \
      libshiboken2-dev              \
      libspdlog-dev                 \
      libsqlite3-dev                \
      libssl-dev                    \
      libtinyxml-dev                \
      libtinyxml2-dev               \
      libx11-dev                    \
      libxaw7-dev                   \
      libxrandr-dev                 \
      libyaml-dev                   \
      libzstd-dev                   \
      lttng-tools                   \
      pkg-config                    \
      pyflakes3                     \
      pybind11-dev                  \
      pydocstyle                    \
      pyqt5-dev                     \
      python3-babeltrace            \
      python3-cairo                 \
      python3-catkin-pkg-modules    \
      python3-deprecated            \
      python3-empy                  \
      python3-flake8                \
      python3-flake8-builtins       \
      python3-flake8-comprehensions \
      python3-flake8-docstrings     \
      python3-flake8-import-order   \
      python3-flake8-quotes         \
      python3-jsonschema            \
      python3-lark                  \
      python3-lxml                  \
      python3-matplotlib            \
      python3-numpy                 \
      python3-opencv                \
      python3-packaging             \
      python3-pycodestyle           \
      python3-pydot                 \
      python3-pygraphviz            \
      python3-pykdl                 \
      python3-pyqt5                 \
      python3-pyqt5.qtsvg           \
      python3-pyside2.qtsvg         \
      python3-rosdistro-modules     \
      python3-rospkg                \
      python3-sip-dev               \
      python3-vcstool               \
      qt5-qmake                     \
      qtbase5-dev                   \
      shiboken2                     \
      tango-icon-theme              \
      uncrustify

## needed for KRex drivers
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      libdw-dev                     \
      libgps-dev                    \
      libpcap-dev                   \
      lm-sensors                    \
      python3-natsort               \
      python3-ntplib                \
      python3-pyproj                \
      python3-semver                \
      python3-transforms3d          \
      python3-unidiff               \
      python3-uvloop

## needed for ros2-control
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      doxygen                       \
      libcap-dev                    \
      librange-v3-dev               \
      python3-filelock              \
      python3-jinja2                \
      python3-typeguard             \
      ruby

## needed for ros2 navigation dependencies
## (some deps had already been included in the main list above) 
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      graphicsmagick-libmagick-dev-compat \
      libceres-dev                  \
      liblapack-dev                 \
      libnanoflann-dev              \
      libsuitesparse-dev            \
      libzmq3-dev                   \
      xtensor-dev

## Copy ros2.repos into container and checkout into src
RUN mkdir -p /root/ros2_jazzy/src
COPY ros2.repos /root/ros2_jazzy
RUN cd /root/ros2_jazzy \
 && vcs import --input ros2.repos src

## https://docs.ros.org/en/jazzy/Installation/Alternatives/Ubuntu-Development-Setup.html#install-dependencies-using-rosdep
## Do this interactively in the container to get the set of apt packages to install.
# rosdep init
# rosdep update
# rosdep install -s --from-paths src --ignore-src -y --skip-keys "fastcdr rti-connext-dds-6.0.1 urdfdom_headers" > /root/rosdep-install-from-paths-output.txt

## This makes the RUN command below use bash, so we can run 'source' in our build step.
SHELL ["/bin/bash", "-c"]

## Set the ccache max size and directory
RUN ccache --set-config=max_size=8G --set-config=cache_dir=/root/.cache/ccache

## Build ROS 2
RUN --mount=type=cache,target=/root/.cache/ccache \
    source /opt/rti.com/rti_connext_dds-6.1.2/resource/scripts/rtisetenv_x64Linux4gcc7.3.0.bash \
 && export CONNEXTDDS_DIR=/opt/rti.com/rti_connext_dds-6.1.2 \
 && cd /root/ros2_jazzy \
 && colcon build --merge-install --cmake-args \
      -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_TESTING=OFF \
      -DCMAKE_C_COMPILER_LAUNCHER="ccache" \
      -DCMAKE_CXX_COMPILER_LAUNCHER="ccache" \
      --packages-skip nav2_bringup nav2_system_tests

## Install synaptic to make searching for packages easier
## Note that update-apt-xapian-index takes a long time
#####################################################################
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      apt-xapian-index \
      synaptic #\
# && update-apt-xapian-index

##  Gazebo Classic
#####################################################################
# https://classic.gazebosim.org/tutorials?tut=install_dependencies_from_source
# https://classic.gazebosim.org/tutorials?tut=install_from_source

# Install packages that Gazebo Classic and dependencies need.
# These are gathered from the install_dependencies_from_source link above
# and trial and error compiling
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      build-essential               \
      cmake                         \
      git                           \
      libavcodec-dev                \
      libavdevice-dev               \
      libavformat-dev               \
      libavutil-dev                 \
      libboost-filesystem-dev       \
      libboost-iostreams-dev        \
      libboost-program-options-dev  \
      libboost-system-dev           \
      libboost-thread-dev           \
      libcurl4-openssl-dev          \
      libfreeimage-dev              \
      libgdal-dev                   \
      libgraphviz-dev               \
      libgts-dev                    \
      libjsoncpp-dev                \
      libpoco-dev                   \
      libprotobuf-dev               \
      libprotoc-dev                 \
      libqwt-qt5-dev                \
      libswscale-dev                \
      libtar-dev                    \
      libtinyxml2-dev               \
      libtinyxml-dev                \
      libusb-1.0-0-dev              \
      libxml2-utils                 \
      libyaml-dev                   \
      libzip-dev                    \
      libzmq3-dev                   \
      libzzip-dev                   \
      protobuf-compiler             \
      ruby                          \
      ruby-dev                      \
      swig                          \
      uuid-dev


# FIXME: For some reason, the above command does not result in Protobuf
# being installed. Running the exact same thing again works.
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      build-essential               \
      cmake                         \
      git                           \
      libavcodec-dev                \
      libavdevice-dev               \
      libavformat-dev               \
      libavutil-dev                 \
      libboost-filesystem-dev       \
      libboost-iostreams-dev        \
      libboost-program-options-dev  \
      libboost-system-dev           \
      libboost-thread-dev           \
      libcurl4-openssl-dev          \
      libfreeimage-dev              \
      libgdal-dev                   \
      libgraphviz-dev               \
      libgts-dev                    \
      libjsoncpp-dev                \
      libpoco-dev                   \
      libprotobuf-dev               \
      libprotoc-dev                 \
      libqwt-qt5-dev                \
      libswscale-dev                \
      libtar-dev                    \
      libtinyxml2-dev               \
      libtinyxml-dev                \
      libusb-1.0-0-dev              \
      libxml2-utils                 \
      libyaml-dev                   \
      libzip-dev                    \
      libzmq3-dev                   \
      libzzip-dev                   \
      protobuf-compiler             \
      ruby                          \
      ruby-dev                      \
      swig                          \
      uuid-dev


## Copy repo files into container
RUN mkdir -p /root/gazebo_classic/src
COPY gazebo-classic.repos /root/gazebo_classic

## Get Gazebo Classic source code
RUN cd /root/gazebo_classic \
 && vcs import --input gazebo-classic.repos src

## Source jazzy underlay and build Gazebo Classic
## Before running Gazebo, user must source the Gazebo setup file which is located
## at gazebo_classic/install/share/gazebo/setup.bash
RUN --mount=type=cache,target=/root/.cache/ccache \
    source /root/ros2_jazzy/install/setup.bash \
 && cd /root/gazebo_classic \
 && colcon build --merge-install --cmake-args \
      -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_TESTING=OFF \
      -DCMAKE_C_COMPILER_LAUNCHER="ccache" \
      -DCMAKE_CXX_COMPILER_LAUNCHER="ccache"

## Install packages that VIPER Rover Software needs
RUN --mount=type=cache,target=/var/cache/apt \
    apt update && apt install -y \
      gdal-bin                   \
      g++-multilib               \
      gcc-multilib


## Set up .bashrc for interactive use
#####################################################################
RUN echo -e '\n#####################################################################\n' >> /root/.bashrc
# Source RTI DDS and ros2 in .bashrc
RUN echo -e '## For now we will use the default rmw dds, so do not source RTI' >> /root/.bashrc
RUN echo -e '#source /opt/rti.com/rti_connext_dds-6.1.2/resource/scripts/rtisetenv_x64Linux4gcc7.3.0.bash' >> /root/.bashrc

RUN echo -e '\n' >> /root/.bashrc
RUN echo -e 'echo "#####################################################################"' >> /root/.bashrc
RUN echo -e 'echo "## To source ros2 jazzy underlay:"' >> /root/.bashrc
RUN echo -e 'echo "source /root/ros2_jazzy/install/setup.bash"' >> /root/.bashrc
RUN echo -e 'echo ""' >> /root/.bashrc
RUN echo -e 'echo "## To use gazebo classic:"' >> /root/.bashrc
RUN echo -e 'echo "source /root/gazebo_classic/install/setup.bash"' >> /root/.bashrc
RUN echo -e 'echo "source /root/gazebo_classic/install/share/gazebo/setup.bash"' >> /root/.bashrc
RUN echo -e 'echo ""' >> /root/.bashrc

RUN echo -e '\n## Setup some aliases for working interactively in the container' >> /root/.bashrc
RUN echo -e '# lxterminal is a decent terminal emulator with minimal depdendencies' >> /root/.bashrc
RUN echo -e 'alias konsole=\"lxterminal\"' >> /root/.bashrc
RUN echo -e 'alias xterm=\"lxterminal\"' >> /root/.bashrc
RUN echo -e '# juffed is a decent graphical text editor with minimal dependencies' >> /root/.bashrc
RUN echo -e 'alias kate=\"juffed\"' >> /root/.bashrc
RUN echo -e 'alias gedit=\"juffed\"' >> /root/.bashrc

RUN echo -e '\n## use ccache' >> /root/.bashrc
RUN echo -e 'export PATH=\"${HOME}/bin:/usr/lib/ccache:${PATH}\"' >> /root/.bashrc

RUN echo -e '\n### See docker-compose.yml for other envionment variables' >> /root/.bashrc
