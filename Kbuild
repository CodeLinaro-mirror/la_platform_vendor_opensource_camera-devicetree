ifeq ($(TARGET_BOARD_PLATFORM),shikra)
dtbo-y += shikra-camera.dtbo \
          shikra-camera-iqs.dtbo
endif

always-y	:= $(dtbo-y) $(dtb-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
