include $(TOPDIR)/rules.mk

PKG_NAME:=meow
PKG_VERSION:=0.31.0
PKG_RELEASE:=1
PKG_MAINTAINER:=Max Lv <max.c.lv@gmail.com>
PKG_HASH:=skip

include $(INCLUDE_DIR)/package.mk

ifeq ($(ARCH),aarch64)
	FILE_ARCH:=meow_$(PKG_VERSION)-1_$(ARCH)-aarch64_cortex-a53.ipk
else ifeq ($(ARCH),x86_64)
	FILE_ARCH:=meow_$(PKG_VERSION)-1_$(ARCH).ipk
else
  PKG_SOURCE:=dummy
endif

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=A tunneling proxy kernel (VPN)
	DEPENDS:=+libc
	URL:=https://github.com/meow-rs/meow-rs
endef

define Package/$(PKG_NAME)/description
  A high-performance, rule-based tunneling proxy kernel in Rust,
  compatible with mihomo (Clash Meta). Static binary; configuration lives in
  /etc/meow/config.yaml, service settings in /etc/config/meow.
endef

define Download/$(PKG_NAME)
        URL:=https://github.com/meow-rs/meow-rs/releases/download/$(PKG_VERSION)/
        URL_FILE:=$(FILE_ARCH)
        FILE:=$(FILE_ARCH)
        HASH:=$(PKG_HASH)
endef

define Build/Prepare
	$(call Build/Prepare/Default)
ifneq ($(CONFIG_PACKAGE_meow),)
	$(call Download,$(PKG_NAME))
endif
endef

define Build/Compile
endef

define Package/$(PKG_NAME)/install
	tar -xOf $(DL_DIR)/$(FILE_ARCH) ./data.tar.gz | tar -xz -C $(1)/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
