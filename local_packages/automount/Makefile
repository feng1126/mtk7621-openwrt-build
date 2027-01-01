include $(TOPDIR)/rules.mk

PKG_NAME:=automount
PKG_VERSION:=1
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/automount
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Automatic USB volume mounting
  DEPENDS:=+block-mount +kmod-usb-storage
  PKGARCH:=all
endef

define Build/Compile
endef

define Package/automount/install
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/11-anonmount $(1)/etc/uci-defaults/
endef

$(eval $(call BuildPackage,automount))
