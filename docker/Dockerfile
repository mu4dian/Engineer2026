# syntax=docker/dockerfile:1

ARG ROS_DISTRO=jazzy
FROM ros:${ROS_DISTRO}-ros-base

SHELL ["/bin/bash", "-c"]
ENV DEBIAN_FRONTEND=noninteractive

# ---- Base developer tools (minimal but practical) ----
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    git \
    gnupg \
    lsb-release \
    locales \
    build-essential \
    cmake \
    pkg-config \
    python3-pip \
    python3-venv \
    python3-colcon-common-extensions \
    python3-rosdep \
    python3-argcomplete \
    && rm -rf /var/lib/apt/lists/*

# Locale (avoid annoying warnings in tools)
RUN locale-gen en_US.UTF-8 && update-locale LANG=en_US.UTF-8
ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8

# ---- ROS 2 components you asked for ----
# ros2_control + controllers + MoveIt2 (meta package)
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-${ROS_DISTRO}-ros2-control \
    ros-${ROS_DISTRO}-ros2-controllers \
    ros-${ROS_DISTRO}-controller-manager \
    ros-${ROS_DISTRO}-joint-state-broadcaster \
    ros-${ROS_DISTRO}-joint-trajectory-controller \
    ros-${ROS_DISTRO}-moveit \
    && rm -rf /var/lib/apt/lists/*

# ---- rosdep init (inside image) ----
# rosdep init might fail if already initialized in base; ignore safely.
RUN rosdep init 2>/dev/null || true && rosdep update

# ---- Workspace layout ----
WORKDIR /ws

# Auto-source ROS on shell start
RUN echo "source /opt/ros/${ROS_DISTRO}/setup.bash" >> /etc/bash.bashrc \
    && echo "export ROS_DISTRO=${ROS_DISTRO}" >> /etc/bash.bashrc

CMD ["bash"]
