KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../datarmnet/*Module.symvers) $(wildcard $(obj)/../dataipa/*Module.symvers) $(wildcard $(obj)/../platform-drivers/*Module.symvers)
export CONFIG_ARCH_KALAMA := y
PD_ROOT := $(abspath $(src)/../platform-drivers)
# SPDX-License-Identifier: GPL-2.0
LINUXINCLUDE := -I$(PD_ROOT)/include/conn_compat/override_inc -I$(PD_ROOT)/include/conn_compat/override_inc/uapi -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc/uapi $(LINUXINCLUDE)
K618_COMMON_FLAGS := -include $(PD_ROOT)/include/shared_compat/k618_compat.h \
             -include $(PD_ROOT)/include/conn_compat/conn_mm_compat.h \
             -I$(PD_ROOT)/include/shared_compat/include \
             -I$(PD_ROOT)/include/shared_compat/include/uapi \
             -I$(PD_ROOT)/include/shared_compat/arch_arm64_include \
             -I$(PD_ROOT)/include/conn_compat/internal_inc \
             -I$(src)/../datarmnet \
             -fno-sanitize=array-bounds -fno-sanitize=local-bounds -Wno-array-bounds \
             -Wno-macro-redefined -Wno-missing-prototypes -Wno-unused-function -Wno-unused-variable \
             -Wno-unused-but-set-variable -Wno-unused-but-set-parameter -Wno-implicit-fallthrough \
             -Wno-format -Wno-enum-conversion -Wno-cast-function-type-strict \
             -Wno-incompatible-pointer-types-discards-qualifiers 
ccflags-y += $(K618_COMMON_FLAGS)
subdir-ccflags-y += $(K618_COMMON_FLAGS)

obj-y := offload/ shs/

# Vendor RMNet sources are mechanically minified; retain type and bounds errors.
subdir-ccflags-y += -Wno-misleading-indentation
ccflags-y += -Wno-misleading-indentation
