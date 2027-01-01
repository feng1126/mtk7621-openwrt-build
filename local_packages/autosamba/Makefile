include $(TOPDIR)/rules.mk

PKG_NAME:=autosamba
PKG_VERSION:=1
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/autosamba
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Automatic Samba shares for USB volumes
  DEPENDS:=+automount +samba4-server +luci-app-samba4 +wsdd2
  PKGARCH:=all
endef

define Build/Compile
endef

define Package/autosamba/install
	$(INSTALL_DIR) $(1)/etc/hotplug.d/block
	$(INSTALL_BIN) ./files/20-smb $(1)/etc/hotplug.d/block/
endef

$(eval $(call BuildPackage,autosamba))
