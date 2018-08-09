Docker or some other setup for the Ubuntu image. https://stackoverflow.com/questions/37906425/booting-gem5-x86-ubuntu-full-system-simulation

set_common_vars don't pass infinitely many vars, just use them from env directly. And rename everything properly.

move all packages... into packages/

explicit kernel configs. First QEMU copy, then our tweaks. To enable build kernel without buildroot.

Linux builtin expect make test with gem5 https://stackoverflow.com/questions/7346929/why-do-we-use-builtin-expect-when-a-straightforward-way-is-to-use-if-else/31540623#31540623

data.cli: instead of CLI vars, use a file with common_config= value, will be saner.