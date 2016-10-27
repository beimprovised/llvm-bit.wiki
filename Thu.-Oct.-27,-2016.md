`>uname -a`

Linux fornax 2.6.32-573.12.1.el6.x86_64 #1 SMP Tue Dec 15 21:19:08 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux

`>lspci | grep NVIDIA`

05:00.0 3D controller: NVIDIA Corporation GK210GL [Tesla K80] (rev a1)

06:00.0 3D controller: NVIDIA Corporation GK210GL [Tesla K80] (rev a1)

84:00.0 3D controller: NVIDIA Corporation GK210GL [Tesla K80] (rev a1)

85:00.0 3D controller: NVIDIA Corporation GK210GL [Tesla K80] (rev a1)

`>source ~/dynamic-switch-llvm-ykt.sh $CUDA_PATH`

`>which clang++`

~/install-llvm-ykt/bin/clang++

`>cd $WORKING_PATH/llvm-ykt/projects/openmp/libomptarget/omptests/t-class`

`>clang++ -v -fopenmp=libomp -fopenmp-targets=nvptx64-nvidia-cuda --cuda-path=/opt/nvidia/cuda -arch=compute_37 -O3 test.cpp`