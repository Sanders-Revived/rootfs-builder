Kernel and Sanders firmware checkouts, release checkpoints, modules and ccache
are retained between local builds. They are disposable and ignored by Git.
The mainline checkpoint stores kernel, QCDT/boot and module artifacts. LK2ND
is needed to boot `boot.img`, but its image is built separately and is not part
of this checkpoint.
The kernel comes from `https://github.com/Sanders-Revived/linux.git` on branch
`barni2000/7.3/develop`; firmware
comes from `https://gitlab.com/vanadium-oss/motorola-msm8953/mainline/sanders-firmware`.
