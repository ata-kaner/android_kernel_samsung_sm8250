# SPDX-License-Identifier: GPL-2.0

QCOM_DTB := ../vendor/qcom
include $(srctree)/arch/$(SRCARCH)/boot/dts/samsung/Makefile.common

ifeq ($(CONFIG_BUILD_ARM64_DT_OVERLAY),y)

SEC_KONA_SPU_DTBO := \
		common/kona-sec-system-update-overlay.dtbo

$(eval $(call sec_dtbo_build, \
		$(SEC_KONA_SPU_DTBO),$(CONFIG_ARCH_KONA),$(SEC_KONA_BASE_DTB)))

endif

dts-dirs += bloomxq
dts-dirs += c1q
dts-dirs += c2q
dts-dirs += f2q
dts-dirs += gts7l
dts-dirs += gts7xl
dts-dirs += r8q
dts-dirs += x1q
dts-dirs += y2q
dts-dirs += z3q

always          := $(dtb-y)
subdir-y        := $(dts-dirs)

clean-files := *.dtb *.dtbo