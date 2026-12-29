# ec2-boot-image-rocky

The Dockerfile builds the installed OS for Rocky Linux 9 and 10. The `RELEASE` argument selects the version. Both use NetworkManager for DHCP, chrony for time and SSM for access. The `latest` tag follows Rocky 10.

`Taskfile.yml` builds a small stage 1 from each finished stage 2 image. The pinned `EC2_INSTALL_BOOT` revision supplies the stage 1 recipe. Keep the two kernels identical for switch root. The memory OS installs the pair. Stage 1 reads S3 before handing over to the installed OS.

The installed OS runs scripts from `/etc/ec2-install-boot/stage2.d/` as root in byte order. The systemd unit orders the service after the data mount. A script failure stops later scripts and leaves SSM available. Keep the service and runner in `rootfs/` consistent with the Ubuntu image.

Run the tests for both releases. `test/pair.sh` compares kernels. `test/boot.sh` boots the installed OS and checks networking, SSM and script behavior. `test/stage1.sh` boots stage 1 with metadata unavailable and checks the retry. The installer repository tests the full handover with fake AWS.
