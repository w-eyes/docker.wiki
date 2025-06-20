Welcome to the docker wiki!

Заметки
Запуск в WSL2
docker run -it --name ros-melodic-ml --rm --gpus all -e DISPLAY=$DISPLAY -e WAYLAND_DISPLAY=$WAYLAND_DISPLAY -e XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR -v /tmp/.X11-unix:/tmp/.X11-unix --volume="/mnt/wslg:/mnt/wslg" -v ~/docker/docker/ubuntu18/ros_ws:/ros_ws ros-melodic-ml

docker run -it --name ros-melodic-ml --rm --gpus all -e DISPLAY=$DISPLAY -e WAYLAND_DISPLAY=$WAYLAND_DISPLAY -e XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR -e MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA  -v /tmp/.X11-unix:/tmp/.X11-unix --volume="/mnt/wslg:/mnt/wslg" -v ~/docker/docker/ubuntu18/ros_ws:/ros_ws ros-melodic-ml