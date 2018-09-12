cleanup the following sections before v2 publish:

- clean the build
- graphics

minimize getting started, keep only most crucial techniques there, even if it means duplicating sections with more complete sections outside. Link to those more complete sections. Use `-a x86_64` on first command to emphasize arch.

build linux kernel manually, explicit kernel configs. First QEMU copy, then our tweaks. To enable build kernel without buildroot. Also look into kernel modules.

Docker or some other setup for the Ubuntu image. https://stackoverflow.com/questions/37906425/booting-gem5-x86-ubuntu-full-system-simulation

finer script argument factoring

Linux `__builtin_expect` make test with gem5 https://stackoverflow.com/questions/7346929/why-do-we-use-builtin-expect-when-a-straightforward-way-is-to-use-if-else/31540623#31540623

`do-release`: get github release upload working through curl API, see code comment.

Do a Linux kernel config bisection detailed example with `ktest`, possibly copy setup from: https://github.com/satoru-takeuchi/elkdat

Decouple port selection from directory selection when using -n, use two separate flags. Otherwise, if you run, checkpoint, start another, then you can't restore gem5 (needs new port but old checkpoint dir).

debug build for QEMU, gem5 already exists with `-t debug`

go nuts and get xen running on QEMU with buildroot guests, failed attempt: http://mgalgs.github.io/2012/03/12/running-xen-under-qemu.html

`./build --debug` and `./run --debug-build` as aliases to `-e debug -t debug`, use case too common.

benchmark gem5.fast

python: trace-boot, allow taking ALL run options, just set some defaults differently

gem5: expose running the tests: `scons build/ARM/tests/opt/quick/se`, etc.

Integrate UML properly in the scripts: https://github.com/cirosantilli/linux-kernel-module-cheat#user-mode-linux

expose gem5 se.py?

--suffix is a build id for buildroot, should also be called a build id...

Review graphics section.

add yocto images as well