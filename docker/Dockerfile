# osrf/ros:foxy-desktop as of 2026-12-28, pinned by digest so rebuilds use the same base
FROM osrf/ros:foxy-desktop@sha256:bd98a36b501ead93655694cb39561f1af21ef73c67d2882765cc9e72826daeea

SHELL ["/bin/bash", "-c"]

RUN apt-get update && apt-get install -y --no-install-recommends \
      python3-colcon-common-extensions \
      python3-rosdep \
      python3-vcstool \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
COPY . /workspace

RUN source /opt/ros/foxy/setup.bash \
    && rosdep update --include-eol-distros \
    && rosdep install --from-paths src --ignore-src --rosdistro foxy -r -y \
    && ./tools/build_workspace.sh mapping

ENTRYPOINT ["/ros_entrypoint.sh"]
CMD ["bash"]