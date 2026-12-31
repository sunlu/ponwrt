# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=airoha-board-tuning
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/airoha-mt7916-affinity
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=MT7916 TX/NAPI CPU affinity tuning for FiberHome HG5585F
endef

define Package/airoha-mt7916-affinity/description
  Separate MT7916 TX and NAPI work across the four A53 cores on the
  FiberHome HG5585F boards.
endef

define Package/airoha-gemtek-fan
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=NCT7802 fan curve setup for Gemtek W1700K/XR1710G
endef

define Package/airoha-gemtek-fan/description
  Program the vendor fan control curve on Gemtek boards with an NCT7802
  hardware monitor.
endef

define Build/Compile
endef

define Package/airoha-mt7916-affinity/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/mt7916_affinity $(1)/etc/init.d/mt7916_affinity
	$(INSTALL_DIR) $(1)/etc/hotplug.d/net
	$(INSTALL_BIN) ./files/99-mt7916-cpu-affinity $(1)/etc/hotplug.d/net/99-mt7916-cpu-affinity
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/99-mt7916-cpu-affinity.uci-defaults $(1)/etc/uci-defaults/99-mt7916-cpu-affinity
	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) ./files/mt7916-cpu-affinity.sh $(1)/usr/libexec/mt7916-cpu-affinity.sh
endef

define Package/airoha-gemtek-fan/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/airoha_fan $(1)/etc/init.d/airoha_fan
endef

$(eval $(call BuildPackage,airoha-mt7916-affinity))
$(eval $(call BuildPackage,airoha-gemtek-fan))
