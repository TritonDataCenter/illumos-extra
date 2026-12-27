#
# This file and its contents are supplied under the terms of the
# Common Development and Distribution License ("CDDL"), version 1.0.
# You may only use this file in accordance with the terms of version
# 1.0 of the CDDL.
#
# A full copy of the text of the CDDL should have accompanied this
# source.  A copy of the CDDL is also available via the Internet at
# http://www.illumos.org/license/CDDL.
#

#
# Copyright 2026 Edgecast Cloud LLC.
#

VER =	jq-1.8.2

include ../Makefile.defs

BUILD32 =
BUILD64 =	yes

CFLAGS.64 +=	-O2
LDFLAGS.64 +=	$(ZASLR)

AUTOCONF_ENV.64 += \
	MAKE="$(MAKE)"

AUTOCONF_OPTS += \
	--disable-shared \
	--disable-docs \
	--with-oniguruma=builtin

include ../Makefile.targ

all: all_autoconf

install: all
	mkdir -p $(DESTDIR)/usr/bin
	mkdir -p $(DESTDIR)/usr/share/man/man1
	ginstall -m 0555 $(VER.64)/jq $(DESTDIR)/usr/bin/jq
	ginstall -m 0444 $(VER.64)/jq.1 $(DESTDIR)/usr/share/man/man1/jq.1
