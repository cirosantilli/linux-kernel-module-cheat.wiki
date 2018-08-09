Docker or some other setup for the Ubuntu image.

set_common_vars don't pass infinitely many vars, just use them from env directly. And rename everything properly.

move all packages... into packages/

explicit kernel configs. First QEMU copy, then our tweaks. To enable build kernel without buildroot.
