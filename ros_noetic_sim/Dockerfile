FROM osrf/ros:noetic-desktop-full

# Gazebo Classic 11 + integração com ROS + MAVROS
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      gazebo11 \
      ros-noetic-gazebo-ros \
      ros-noetic-gazebo-ros-pkgs \
      ros-noetic-mavros \
      ros-noetic-mavros-extras \
      geographiclib-tools \
      python3-pip && \
    geographiclib-get-geoids egm96-5 && \
    apt-get clean && rm -rf /var/lib/apt/lists/*
