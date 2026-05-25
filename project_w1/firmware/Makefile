# W1 "firmware" — two parts (see README.md)
#
# 1) Chip FW in ../common/fucode_em4.h  — NOT rebuilt here (vendor prebuilt)
# 2) RF config *.txt in this directory   — copy to rootfs /lib/firmware/aml/

FUCODE_HDR := ../common/fucode_em4.h
RF_FILES   := aml_wifi_rf.txt aml_wifi_rf_0321.txt aml_wifi_rf_ampak.txt \
	      aml_wifi_rf_fn_link.txt aml_wifi_rf_iton.txt
# Default install path for OpenWrt / linux-amlogic (wifi_hal_cmd.c)
INSTALL_DIR ?= $(CURDIR)/install/lib/firmware/aml

.PHONY: all clean install check

all: check
	@echo "firmware: RF configs ready in $(CURDIR)/"
	@ls -1 $(RF_FILES) 2>/dev/null || true
	@echo "firmware: chip image is $(FUCODE_HDR) (prebuilt, not compiled here)"

check:
	@test -f "$(FUCODE_HDR)" || \
		(echo "ERROR: missing $(FUCODE_HDR). Need full w1-aml/vendor package." && exit 1)
	@ls $(RF_FILES) >/dev/null 2>&1 || \
		(echo "ERROR: missing aml_wifi_rf*.txt. Run: git checkout f652670 -- project_w1/firmware/" && exit 1)

# Deploy RF tables for runtime request_firmware()
install: check
	@mkdir -p "$(INSTALL_DIR)"
	@cp -v $(RF_FILES) "$(INSTALL_DIR)/"
	@echo "Installed to $(INSTALL_DIR)/"
	@echo "On device: depmod not required for firmware files."

clean:
	@rm -rf install
