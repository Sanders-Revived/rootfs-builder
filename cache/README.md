Kernel and Sanders firmware checkouts, release checkpoints, modules and ccache
are retained between local builds. They are disposable and ignored by Git.
The mainline checkpoint stores kernel, QCDT/boot and module artifacts; LK2ND is
built separately and is not part of this cache checkpoint.
The kernel comes from `https://gitlab.com/vanadium-oss/msm8953/Mainline/linux.git`
on branch `msm8953/latest`; firmware
comes from `https://gitlab.com/vanadium-oss/motorola-msm8953/mainline/sanders-firmware`.
