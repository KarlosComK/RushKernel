#
# Copyright (C) 2015 MediaTek Inc.
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License version 2 as
# published by the Free Software Foundation.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU General Public License for more details.
#

ccflags-y += -I$(srctree)/drivers/gpu/mediatek/gpufreq/include/
ccflags-y += -I$(srctree)/drivers/misc/mediatek/include/
ccflags-y += -I$(srctree)/drivers/misc/mediatek/include/mt-plat/mt6765/include/mach/
ccflags-y += -I$(srctree)/drivers/misc/mediatek/thermal/mt6765/inc/mach/
ccflags-y += -I$(srctree)/drivers/misc/mediatek/power_throttling/
ccflags-y += -I$(srctree)/drivers/misc/mediatek/base/power/mt6765/
ccflags-y += -I$(srctree)/drivers/misc/mediatek/base/power/include/
ccflags-y += -I$(srctree)/drivers/clk/mediatek/

obj-$(CONFIG_MTK_GPU_SUPPORT) += mtk_gpufreq_mt6765.o
mtk_gpufreq_mt6765-y := mtk_gpufreq_core.o

# Experimental GPU overclock: 920 MHz through POST_DIV2 instead of POST_DIV4.
# Disabled by default; enable with "make ... MTK_GPU_OC=y" (see
# mtk_gpufreq_core.h, GPU_OC_POST_DIV2_EXPERIMENTAL).
ccflags-$(MTK_GPU_OC) += -DGPU_OC_POST_DIV2_EXPERIMENTAL=1
