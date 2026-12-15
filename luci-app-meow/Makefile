include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-meow
PKG_VERSION:=0.31.3
PKG_RELEASE:=1
PKG_MAINTAINER:=Max Lv <max.c.lv@gmail.com>
PKG_HASH:=skip

include $(INCLUDE_DIR)/package.mk

ifeq ($(ARCH),aarch64)
	FILE_ARCH:=luci-app-meow_$(PKG_VERSION)-1_all.ipk
else ifeq ($(ARCH),x86_64)
	FILE_ARCH:=luci-app-meow_$(PKG_VERSION)-1_all.ipk
else
  PKG_SOURCE:=dummy
endif

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=LuCI for a tunneling proxy kernel (VPN)
	DEPENDS:=+libc +luci-base +meow +curl
	URL:=https://github.com/meow-rs/meow-rs
endef

define Package/$(PKG_NAME)/description
  LuCI support for meow: status overview, YAML config editor,
  service and transparent-proxy (gateway / side-router) settings, per-client
  proxy bypass, opt-in ARP-based client steering, logs, and the built-in meow
  web panel embedded in LuCI. Client steering uses the built-in unicast ARP
  sender.
endef

define Download/$(PKG_NAME)
        URL:=https://github.com/meow-rs/meow-rs/releases/download/v$(PKG_VERSION)/
        URL_FILE:=$(FILE_ARCH)
        FILE:=$(FILE_ARCH)
        HASH:=$(PKG_HASH)
endef

define Build/Prepare
	$(call Build/Prepare/Default)
ifneq ($(CONFIG_PACKAGE_luci-app-meow),)
	$(call Download,$(PKG_NAME))
endif
endef

define Build/Compile
endef

define Package/$(PKG_NAME)/install
	tar -xOf $(DL_DIR)/$(FILE_ARCH) ./data.tar.gz | tar -xz -C $(1)/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
