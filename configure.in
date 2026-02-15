AC_INIT(configure.in)
AM_INIT_AUTOMAKE(gnome-pilot-conduits,4.0.1)
RELEASE=1
AC_SUBST(RELEASE)

AM_PROG_LIBTOOL

AM_MAINTAINER_MODE
AM_CONFIG_HEADER(config.h)

dnl Intltool removed — using gettext native features
dnl AM_GLIB_GNU_GETTEXT (below) provides gettext infrastructure

AC_ISC_POSIX
AC_PROG_CC
AC_PROG_CXX
AC_PROG_YACC
AC_STDC_HEADERS
AC_ARG_PROGRAM
AC_TYPE_SIGNAL

PKG_PROG_PKG_CONFIG

dnl ******************************
dnl Library Checks
dnl ******************************
LIBGTK_REQUIRED="gtk4 >= 4.6"
GNOME_PILOT_REQUIRED="gnome-pilot-4.0 >= 4.0.0"
LIBXML_REQUIRED="libxml-2.0"

PKG_CHECK_MODULES(GNOME_PILOT_CONDUITS,
[
	$LIBGTK_REQUIRED
	$GNOME_PILOT_REQUIRED
	$LIBXML_REQUIRED
])
AC_SUBST(GNOME_PILOT_CONDUITS_CFLAGS)
AC_SUBST(GNOME_PILOT_CONDUITS_LIBS)

dnl ******************************
dnl Pilot Link Version Check
dnl ******************************
plversion=`$PKG_CONFIG --variable=gnomepilot_plversion gnome-pilot-4.0`
pl_mi=`echo $plversion|sed 's/\([[0-9]]*\).\([[0-9]]*\).\([[0-9]]*\).*/\2/'`

if test $pl_mi -ge 12; then
	AC_DEFINE(PILOT_LINK_0_12,,[Building against pilot-link 0.12.0 or greater])
fi

dnl **************************************************
dnl * Conduit files
dnl **************************************************
GPC_CONDUIT_RULE=$srcdir/conduit.mk
AC_SUBST_FILE(GPC_CONDUIT_RULE)

dnl **************************************************
dnl * internationalization support
dnl **************************************************
GETTEXT_PACKAGE=gnome-pilot-conduits
AC_SUBST(GETTEXT_PACKAGE)
AC_DEFINE_UNQUOTED(GETTEXT_PACKAGE, "$GETTEXT_PACKAGE", [gettext package name])
AM_GLIB_GNU_GETTEXT

AC_OUTPUT([
Makefile
email/Makefile
expense/Makefile
memo_file/Makefile
time/Makefile
gnome-pilot-conduits.spec
po/Makefile.in
])
